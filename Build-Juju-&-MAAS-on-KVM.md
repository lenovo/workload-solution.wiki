# JUJU & MAAS on KVM
<b>operation on this page is all executed by root.</b>
<p>.</p>
<p>.</p>











## step 1: Install KVM
<p>Asume you have a physical server with CentOS7.</p>
<p>Here is the commands you can install KVM on your host.</p>

<pre>
yum install -y qemu-kvm qemu-img virt-manager libvirt libvirt-python libvirt-client virt-install virt-viewer
</pre>
<p>after finished install you can open the virt manager console with command below:</p>
<pre>
virt-manager
</pre>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/virt-manager_console.PNG)

<p>.</p>
<p>.</p>









## setp 2:Create & config the network on KVM
<p>you have to create a network for maas.and the network has to be able to access the internet.</p>
<p>so, the most simple network is to povide one with NAT type.</p>
<p>here is the topoloygy of the network.</p>

![network topology](https://github.com/lenovo/workload-solution/blob/master/juju_maas/network_topology.png)


<p>on the virt manager console you need to click by the sequence below</p>

<pre>
Edit --> Conection Details --> Virtual Networks --> add button on the below.
</pre>
![step of create network](https://github.com/lenovo/workload-solution/blob/master/juju_maas/create_network.png)

<p>after this, it will show you a page has 4 steps to config the network you want to create.</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/config_network_step1-4.PNG)

<p>usage of these 4 steps:</p>
<pre>
step1:name of the network
step2:IPv4 network segment
step3:IPv6 page
step4:connection with physical network.
</pre>
this is what we should do:
<pre>
step1: any name you like, e.g.: 'maas-nat'
step2: enable IPV4, set it with the value haven't used by other network. e.g.: 192.168.100.0/24 and disable the DHCPv4. and disable the Static Route Definition 
step3: just leave it 
step4: enable Forwarding to phtysical, choose the Destination with the device which can real connect to the internet. and set the Mode with "NAT"
then click Finish
</pre>

<p>.</p>
<p>.</p>










## setp 3:Create machine for juju maas and baremetal node
<p>now you can use the shell script to create these machines.</p>
<p>in these shell. you may need change these 2 parameters on you env.</p>

<pre>
#the path of OS image you need provide.
iso_image="/mnt/sdd/iso/ubuntu-16.04.2-desktop-amd64.iso"

#the path you want to store you Virtual Machine
pool_path="/mnt/sdd/"
</pre>


<p>shell for juju:</p>
<pre>
#!/bin/bash
iso_image="/mnt/sdd/iso/ubuntu-16.04.2-desktop-amd64.iso"
pool_path="/mnt/sdd/"


vm_name="juju-machine1604"
vcpus=4
memory=4096
disk_size=128

virt-install \\
  --name $vm_name \\
  --vcpus $vcpus \\
  --cpu host-passthrough \\
  --memory $memory \\
  --cdrom "$iso_image" \\
  --disk path=${pool_path}/${vm_name}.img,format=qcow2,size=$disk_size,bus=virtio,cache=writeback \\
  --network network='maas-nat',model=virtio \\
  --noautoconsole
</pre>


<p>shell for maas:</p>
<pre>
#!/bin/bash
iso_image="/mnt/sdd/iso/ubuntu-16.04.2-desktop-amd64.iso"
pool_path="/mnt/sdd/"

vm_name="maas-machine1610"
vcpus=4
memory=4096
disk_size=128

virt-install \\
  --name $vm_name \\
  --vcpus $vcpus \\
  --cpu host-passthrough \\
  --memory $memory \\
  --cdrom "$iso_image" \\
  --disk path=${pool_path}/${vm_name}.img,format=qcow2,size=$disk_size,bus=virtio,cache=writeback \\
  --network network='maas-nat',model=virtio \\
  --noautoconsole
</pre>


<p>shell for baremetal:</p>
<pre>
#!/bin/bash
pool_path="/mnt/sdd/"

vm_name="maas-node"
vcpus=2
memory=4096
disk_size=40

for i in $(seq 0 1 9)
do
        virt-install \\
                --name $vm_name$i \\
                --vcpus $vcpus \\
                --cpu host-passthrough \\
                --memory $memory \\
                --pxe\\
                --boot hd \\
                --disk path=${pool_path}/${vm_name}$i.img,format=qcow2,size=$disk_size,bus=virtio,cache=writeback \\
                --network network='maas-nat',model=virtio \\
                --noautoconsole
        sleep 3
done
</pre>
<p>this script may not be able to enable the bootorder with PXE first. If that happens, you should make it manual</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/boot_order.PNG)
<p>.</p>
<p>.</p>










## setp 4:install MAAS
on maas machine.
<pre>
apt-get udpate
apt-get install -y maas
apt-get install -y libvirt-bin

chsh -s /bin/bash maas
su - maas
ssh-keygen -f ~/.ssh/id_rsa -N ''

#create a user for maas.
#you can login the UI with user on page http://localhost:5240/MAAS
maas createadmin --username=admin --email=admin@example.com
</pre>

<p>after image synced.you can add chassis to manage machines(maas-nodes) on the KVM host</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/add_chassis.PNG)

<p>here's the address of the chassis:</p>
<pre>
qemu+ssh://root@192.168.37.1/system
</pre>

<p>now you can see all maas-nodes on host has been added to maas.</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/nodes_page.PNG)

<p>after the maas-nodes added, the the next step is to commission.</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/commission.png)

<p>when the commission is finished, the state of these nodes will change into "ready"</p>
<p>now you can deploy it with the OS you like.And it is alse ready to be used by juju.</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/deploy.png)

<p>.</p>
<p>.</p>










## setp 5:install Juju
<pre>
</pre>

<p>.</p>
<p>.</p>









## setp 6:connect Juju & MAAS
<pre>
</pre>

<p>TBD about step5 step6 </p>

<p>or you can ref https://my.oschina.net/u/2328235/blog/1490498</p>

<p>I'ill finish it later.</p>

