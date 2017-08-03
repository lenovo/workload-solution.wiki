# JUJU & MAAS on KVM
operation of this page is all exec by root.

## step 1: install KVM
Asume you have a physical server with CentOS7.
Here is the commands you can install KVM on your host.

`yum install -y qemu-kvm qemu-img virt-manager libvirt libvirt-python libvirt-client virt-install virt-viewer`

## setp 2:config the network of KVM
after finished install KVM you need create a network。

`virt-manager`

on the virt manager console you need to click by the sequence below

`Edit --> Conection Details --> Virtual Networks --> add button on the below.`
