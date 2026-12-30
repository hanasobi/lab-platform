# Bootstrap

From an empty machine to the running platform, in the order of this file.
Every section ends with checks. Do not continue while a check fails.

| Section | What | How | Where |
|---|---|---|---|
| 1 | Operating system | by hand | console |
| 2 | Access and network | by hand | console, then SSH |
| 3 | Node setup | Ansible | SSH on the node |
| 4 | Cluster | `kubeadm init` | SSH on the node |
| 5 | Network | `kubectl`, `helm` | SSH on the node |
| 6 | Argo CD | `helm`, `kubectl` | SSH on the node |
| 7 | After the bootstrap | by hand | SSH on the node |

Sections 1 to 3 apply to every node. Sections 4 to 7 run once per cluster,
on the first control plane node. Joining further nodes and upgrades are not
part of this file yet.

Status: sections 3 to 7 were run in one go on node-01 on 19 October 2026,
after "Reset a node", with Cilium 1.19.4. Not tested with the versions
changed since then. Sections 1 and 2 describe how node-01 was installed in
July 2026.

Values used below (node-01):

| | |
|---|---|
| Host name, also the Kubernetes node name | `node-01` |
| Address | `192.168.1.51/24`, gateway and DNS `192.168.1.1` |
| LAN interface | `enp9s0` |
| Volume group | `ubuntu-vg` |

## 1. Operating system

Ubuntu Server 24.04 LTS from a USB stick. In the installer:

- Network: leave on DHCP. The fixed address follows in section 2.
- Storage: "Use an entire disk", LVM on, encryption off. Leave the root
  volume at the proposed size of about 100 GB. The rest of the volume group
  must stay free, section 3 creates the other volumes from it.
- Server name: the host name from the table above. It becomes the name of
  the Kubernetes node and cannot be changed later without effort.
- Install the OpenSSH server.
- Do not select any snaps.

Checks after the first boot:

    hostnamectl --static        # node-01
    sudo vgs                    # ubuntu-vg with about 1.7 TB free

## 2. Access and network

SSH key from the workstation, then switch off password logins on the node:

    ssh-copy-id <user>@<current address>

    sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
    sudo systemctl restart ssh

Fixed address. Create `/etc/netplan/60-static.yaml`:

    network:
      version: 2
      renderer: networkd
      ethernets:
        enp9s0:
          dhcp4: false
          dhcp6: false
          addresses:
            - 192.168.1.51/24
          routes:
            - to: default
              via: 192.168.1.1
          nameservers:
            addresses:
              - 192.168.1.1

Disable the file of the installer (`50-cloud-init.yaml` or
`00-installer-config.yaml`, see `ls /etc/netplan`), keep cloud-init from
writing it again, then apply:

    sudo chmod 600 /etc/netplan/60-static.yaml
    sudo mv /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.disabled
    echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
    sudo netplan try

`netplan try` rolls back after 120 seconds unless confirmed with Enter. Over
SSH the session dies when the address changes: open a second session on the
new address, then confirm in the first one. At the console `sudo netplan
apply` is simpler.

Bring the system up to date. Reboot if a new kernel was installed:

    sudo apt-get update && sudo apt-get upgrade -y
    ls /var/run/reboot-required 2>/dev/null && sudo reboot

Checks:

    ip -4 -o addr show scope global     # 192.168.1.51 on enp9s0
    ip route show default               # via 192.168.1.1
    ping -c 2 archive.ubuntu.com
    sudo sshd -T | grep -i '^passwordauthentication'    # no

## 3. Node setup

The playbook runs on the node itself. It needs a file
`ansible/vars/<hostname>.yaml`. For a new node copy `vars/node-01.yaml`,
adjust it and commit it first.

    sudo apt-get install -y git ansible
    git clone https://github.com/hanasobi/lab-platform.git ~/lab-platform
    cd ~/lab-platform/ansible
    ansible-playbook node.yaml -K

`-K` asks for the sudo password. The playbook creates and mounts the
volumes, switches off swap, installs containerd and the Kubernetes packages
in the versions from `vars/common.yaml` and puts them on hold. On a control
plane node it also installs helm, cilium, kubeseal, etcdctl and etcdutl and the
scripts for etcd snapshots, pod cleanup and power-off.

To see what a run would change without changing anything:

    ansible-playbook node.yaml -K --check --diff

Checks:

    swapon --show                       # no output
    df -h /var/lib/containerd /var/lib/local-path-provisioner /var/lib/etcd
    sudo ls -A /var/lib/etcd            # no output, kubeadm needs it empty
    apt-mark showhold                   # containerd kubeadm kubectl kubelet
    containerd --version && kubeadm version -o short
    busctl get-property org.freedesktop.login1 /org/freedesktop/login1 \
      org.freedesktop.login1.Manager InhibitDelayMaxUSec    # t 120000000
    helm version --short && cilium version --client | head -1 && etcdctl version | head -1

Each of the three paths in the `df` output must be a file system of its own
and not `/`.

On a fresh installation reboot once and repeat the first two checks. That
proves the entries in `/etc/fstab`. Until section 4 the kubelet restarts in
a loop, which is expected.

## 4. Cluster

Check the addresses and the version in `bootstrap/kubeadm-config.yaml`,
then:

    cd ~/lab-platform
    sudo kubeadm init --config bootstrap/kubeadm-config.yaml

    mkdir -p ~/.kube
    sudo cp /etc/kubernetes/admin.conf ~/.kube/config
    sudo chown "$(id -u):$(id -g)" ~/.kube/config

The output ends with a join command that contains a token. It is valid for
24 hours and not needed here. Do not store it anywhere.

Checks:

    kubectl get nodes                   # node-01 NotReady
    kubectl get pods -A                 # CoreDNS Pending, the rest Running
    kubectl get node node-01 -o jsonpath='{.spec.taints}{"\n"}'
    kubectl -n kube-system get ds kube-proxy
    sudo grep -i shutdown /var/lib/kubelet/config.yaml

- `NotReady` and `Pending` are expected: there is no pod network yet.
- The four control plane pods may show a few restarts right after init
  (7 on node-01 in October 2026). That is fine as long as the number stays
  the same a few minutes later.
- The taints must show `node.kubernetes.io/not-ready` only. A taint
  `node-role.kubernetes.io/control-plane` would keep all ordinary pods off
  the node.
- `kube-proxy` must be `NotFound`. Cilium replaces it.
- The kubelet values must be `2m0s` and `30s`.

## 5. Network

Gateway API CRDs first. Cilium requires them before Gateway API is enabled.
Cilium 1.20 needs at least v1.6.1, the file in the repository is v1.6.3.

    kubectl apply --server-side -f components/gateway-api-crds/standard-install.yaml

Cilium:

    helm repo add cilium https://helm.cilium.io
    helm install cilium cilium/cilium --version 1.20.6 \
      -n kube-system -f components/cilium/values.yaml
    kubectl -n kube-system rollout status ds/cilium
    cilium status --wait

The Cilium Helm release is not managed by Argo CD. Upgrade it with
`helm upgrade` and the same values file.

Checks:

    kubectl get nodes                                     # Ready
    kubectl -n kube-system get pods -l k8s-app=kube-dns   # Running
    kubectl get gatewayclass                              # cilium, ACCEPTED True
    cilium config view | grep -E 'kube-proxy-replacement|enable-wireguard|enable-gateway-api|enable-l2-announcements'

Recommended after a new installation, takes 10 to 20 minutes:

    cilium connectivity test
    kubectl get ns -o name | grep cilium-test | xargs -r kubectl delete

The test does not always remove its namespaces, hence the second command.
With Cilium 1.19 the check `check-log-errors` failed because the CRDs had no
TLSRoute. The CRDs of v1.6 include it, so that failure is no longer expected.

Four tests named `client-egress-l7-*tls-headers*` fail with Cilium 1.20.6
and HTTP 503. The default target one.one.one.one serves a P-384 certificate
since December 2026, which this Envoy build rejects. See cilium/proxy pull
request 2212. Harmless here, no policy intercepts TLS.

## 6. Argo CD

    helm repo add argo https://argoproj.github.io/argo-helm
    helm install argocd argo/argo-cd --version 10.10.2 \
      -n argocd --create-namespace \
      -f components/argocd/values.yaml --wait --timeout 10m

Use the chart version from `apps/argocd.yaml`. The release name must be
`argocd`.

Key pair of Sealed Secrets, before the root application. The controller
creates a key of its own if it finds none, and then cannot decrypt anything
in this repository. Get `sealed.key` and `sealed.crt` from the password
manager, copy them to `/dev/shm/ss` on the node (a RAM disk), then:

    kubectl -n kube-system create secret tls sealed-secrets-key-lab \
      --cert=/dev/shm/ss/sealed.crt --key=/dev/shm/ss/sealed.key
    kubectl -n kube-system label secret sealed-secrets-key-lab \
      sealedsecrets.bitnami.com/sealed-secrets-key=active
    rm -r /dev/shm/ss

Root application:

    kubectl apply -f bootstrap/root.yaml

From here on Argo CD installs everything under `apps/` and manages itself.
Do not use `helm upgrade` for Argo CD after this step.

Checks, a few minutes later:

    kubectl get applications -n argocd      # all Synced and Healthy
    kubectl -n gateway get gateway lab      # 192.168.1.240, PROGRAMMED True
    kubeseal --fetch-cert | diff - components/sealed-secrets/sealing-cert.pem \
      && echo "sealing key ok"

From the workstation:

    # in a copy of this repository
    curl -s --cacert components/cert-manager/lab-ca.crt -o /dev/null \
      -w '%{http_code}\n' https://hubble.lab.home.arpa/    # 200

## 7. After the bootstrap

Argo CD admin password. Read the initial one, change it in the UI, then
delete the secret:

    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
    kubectl -n argocd delete secret argocd-initial-admin-secret

The UI is at `https://argocd.lab.home.arpa`, user `admin`. The workstation
needs two things, once each:

- An entry in `/etc/hosts` that points the name to 192.168.1.240.
- The CA `components/cert-manager/lab-ca.crt` as a trusted root. On macOS:

      sudo security add-trusted-cert -d -r trustRoot -p ssl \
        -k /Library/Keychains/System.keychain lab-ca.crt

The CA is the same after a new bootstrap, so this step is not repeated.

If the gateway does not work, open the UI through an SSH tunnel. The first
command runs on the workstation and opens a session on the node, the second
one runs in that session. The tunnel encrypts the plain HTTP:

    # on the workstation
    ssh -L 8080:localhost:8080 <user>@192.168.1.51
    # on the node, in the session just opened
    kubectl port-forward svc/argocd-server -n argocd 8080:80

Then open `http://localhost:8080` on the workstation. If the port-forward
reports "address already in use", the tunnel command was run on the node by
mistake: `exit` that session and start the tunnel on the workstation.

Run the playbook a second time. It starts the two timers, which it only
enables while there is no cluster. Expected: `changed=1` (one task starts
both timers), `failed=0`. A third run must report `changed=0`.

    cd ~/lab-platform/ansible
    ansible-playbook node.yaml -K
    systemctl list-timers etcd-snapshot.timer k8s-prune-terminated.timer --no-pager

First etcd snapshot:

    sudo systemctl start etcd-snapshot.service
    sudo ls -lh /var/backups/etcd

Power cycle. Switch off, switch on, wait about three minutes:

    sudo node-off

    kubectl get pods -A
    kubectl get applications -n argocd
    systemctl status k8s-prune-terminated.service

What a new bootstrap does not bring back:

- The Argo CD admin password. It is the initial one again.
- Write access to this repository after a disk failure. The deploy key lives
  on the node only. Create a new one and register it on GitHub.
- Data on persistent volumes.
- The key pair of Sealed Secrets. It comes from the password manager, see
  section 6.

## Reset a node

To repeat sections 3 to 7 on a node that already ran them. The script
removes the cluster and everything the playbook installed. It keeps the
operating system, the network configuration, the volumes and
`/var/lib/local-path-provisioner`. Details are in its header.

Before: everything in `~/lab-platform` is committed and pushed.

Expected output that is no error:

- `Failed to remove containers ... DeadlineExceeded` from `kubeadm reset`.
  Stopping a pod also tears down its network, which needs the Cilium agent
  that is going away. The reset waits about two minutes and continues. The
  leftover containers die with the reboot.
- The Cilium interfaces in the final listing. They go with the reboot.

    cd ~/lab-platform && git status
    sudo ./bootstrap/teardown-node.sh
    sudo reboot

The reboot is part of the procedure. The script leaves the Cilium
interfaces alone on purpose, only the reboot removes them. Deleting them on
a running node cuts the network connection of the machine.

After the reboot continue with section 3, without the `git clone`.
