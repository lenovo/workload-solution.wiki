# JUJU & MAAS on KVM
## step 1: install KVM
we asume you have a physical server with CentOS7.
here is commands you can install KVM on your host.

`yum install -y qemu-kvm qemu-img virt-manager libvirt libvirt-python libvirt-client virt-install virt-viewer`

## setp 2:config the network of KVM
after finished install KVM 