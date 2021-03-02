First if you are new to Kubernetes you should have a closer look at the following links to get a rough initial
understanding about Kubernetes.

* [Concept](https://kubernetes.io/docs/concepts/)
* [Basics](https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes)
* [Planing](https://kubernetes.io/docs/concepts/cluster-administration/)
* [Networking](https://sookocheff.com/post/kubernetes/understanding-kubernetes-networking-model/)
* [Docker](https://docs.docker.com/get-started/overview/)

# Installation

How to install a Kubernetes Cluster on [LXC-Container](https://linuxcontainers.org/)

## Proxmox

### Create LXC-Container

First we will create a new LXC-Container with the following Options.

```text
privileged
at least 2 cpu cores
swap 0 #IMPORTANT!
```

### Configure LXC-Container

Once the LXC container has been created, the next step is to configure it. To do this, the following commands must be
executed on the **Proxmox host**.

```shell
# container configuration (Execute on proxmox host)
nano /etc/pve/lxc/<containerId>.conf

# insert in container config
features: mount=nfs,nesting=1
lxc.apparmor.profile: unconfined
lxc.cap.drop: 
lxc.cgroup.devices.allow: a
lxc.mount.auto: proc:rw sys:rw

# run inside the container
pct enter <container-id>   # enters the running LXC-Container 
echo '#!/bin/sh -e
mount --make-rshared /' > /etc/rc.local
echo 'L /dev/kmsg - - - - /dev/console' > /etc/tmpfiles.d/kmsg.conf

# if you want to activate the Login via SSH and SFTP (optional)
nano /etc/ssh/sshd_config

PermitRootLogin yes         # uncomment and yes
PubkeyAuthentication yes    # uncomment
AuthorizedKeysFile          # uncomment
PasswordAuthentication yes  # uncomment

reboot
```

After the container has been rebooted, the Kubernetes installation can be started.

## Kubernetes

To make the installation of Kubernetes as easy as possible, this repository contains two installers, one for Debian (
Tested on [Debian Buster](https://www.debian.org/releases/)) and one for Ubuntu (Tested
on [Ubuntu 18.04.5 LTS](https://wiki.ubuntu.com/Releases)). To clone this repository to the server, you need Git. To
install git on your Server you need to run this command,

```shell
apt install git
```

If git has been installed, the repository can be cloned with,

```shell
git clone https://github.com/Venus-Werbeagentur-GmbH/simple-kubernetes
```

Once the repository has been cloned, only read, write and execute rights to the installer need to be assigned, and once
this has been done, the installer can be executed.

```shell
chmod 776 ./simple-kubernetes/debian_installer.sh # for debian
chmod 776 ./simple-kubernetes/ubuntu_installer.sh # for ubuntu

./simple-kubernetes/debian_installer.sh
# or
./simple-kubernetes/ubuntu_installer.sh
```

Once the installer has been executed, it takes about 5 to 10 minutes until this selection menu appears.

```text
1) master
2) node   
3) quit
Please chose a configuration type: <1, 2 or 3>
```

Depending on what you want to install, enter 1 (master) 2 (node) or 3 (quit)
(If no master exists yet, this should be installed first). 
If you want to install a Node have a closer look to the **Node** Point.

### Master

After the master has been installed, [networking](https://kubernetes.io/docs/concepts/cluster-administration/networking)
must be taken care of before a node can join the cluster. In this example I will
use [Flannel](https://github.com/flannel-io/flannel) as Networking 'software' because it's easy to use and install, but
you can also use [Calico](https://docs.projectcalico.org/getting-started/kubernetes/)
(If you're not sure which to
use, [here's](https://rancher.com/blog/2019/2019-03-21-comparing-kubernetes-cni-providers-flannel-calico-canal-and-weave/)
a comparison of flannel and calico).

To deploy Flannel on your Kubernetes Cluster you have to execute the following commands.

```shell
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
kubectl get pods --all-namespaces # to see if the CoreDNS are now running
```

If it works the [CoreDNS](https://kubernetes.io/docs/tasks/administer-cluster/coredns/) should now run.

![CoreDNS](./images/master_coredns.png "CoreDNS")

### Node

To join a node to the Kubernetes cluster, a join token must first be created on the master.

```shell
kubeadm token create --print-join-command
```

This command must then be specified when installing the node. To ignore system error messages, the following argument
must be appended.

```shell
# argument
--ignore-preflight-errors=SystemVerification

# example
kubeadm join 1.0.0.0:6443 --token 9efbj6.f8aw9sdasdantas23igqr \
    --discovery-token-ca-cert-hash sha256:27009832a4asda507f0fc5a1234da0fasdasda461a1b23685c6c945d400387e830633 --ignore-preflight-errors=SystemVerification
```

To see if the Node successfully joined the node you can execute the following command on the master.

```shell
kubectl get nodes --all-namespaces
```

![Nodes](./images/master_nodes.png "Nodes")

## Troubleshooting

### Proxmox Kernel

![Kernel](./images/proxmox_kernel.png "Kernel")

If you install the headers on the host, they are not available in the Container as the Container has a separate
filesystem, which normally isn't shared with the host.

The Container (CT) shares the Linux Kernel with the Proxmox VE host.So, the Container cannot install new kernel modules
as those would affect the security of the Proxmox VE host and other Container running there.

#### Solution
https://forum.proxmox.com/threads/lxc-add-linux-kernel_modules.74473/
https://forum.proxmox.com/threads/the-dkms-command-will-output-your-kernel-headers-for-kernel-5-4-78-2-pve-cannot-be-found.83111/

```shell
wget http://download.proxmox.com/debian/pve/dists/buster/pvetest/binary-amd64/pve-headers-5.4.78-2-pve_5.4.78-2_amd64.deb # execute on proxmox host!
dpkg -i pve-headers-5.4.78-2-pve_5.4.78-2_amd64.deb
```

### Swap

![Swap](./images/proxmox_swap.png "Swap")

Occurs when the swap of the host system isn't deactivated.

#### Solution

```shell
sysctl vm.swappiness=0
swapoff -a
pct enter <container-id>
reboot
```

## Sources

- https://kubernetes.io/docs
- https://docs.docker.com
- https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes
- https://sookocheff.com/post/kubernetes/understanding-kubernetes-networking-model
- https://linuxcontainers.org
- https://www.debian.org
- https://wiki.ubuntu.com
- https://github.com/flannel-io/flannel
- https://docs.projectcalico.org
- https://forum.proxmox.com