# JUJU & MAAS on KVM
<b><u>operations on this page are all executed by root.</u></b>
<p>.</p>
<p>.</p>











## step 1: Install KVM
<p>Asume you have a physical server with CentOS7.</p>
<p>Here is the commands you can install KVM on your host.</p>

<pre>
yum install -y qemu-kvm qemu-img virt-manager libvirt libvirt-python libvirt-client virt-install virt-viewer
</pre>
<p>after the installation finished, you can open the virt manager console with command:</p>
<pre>
virt-manager
</pre>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/virt-manager_console.PNG)

<p>.</p>
<p>.</p>









## setp 2:Create & config the network on KVM
<p>you have to create a network for maas.and the network has to be able to access the internet.</p>
<p>so, the most simple network is to povide one with NAT type.</p>
<p>here is the topology of the network.</p>

![network topology](https://github.com/lenovo/workload-solution/blob/master/juju_maas/network_topology.png)


<p>on the virt manager console you need to click by the sequence below</p>

<pre>
Edit --> Conection Details --> Virtual Networks --> add button on the bottom.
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










## setp 3:Create machine for juju and maas and baremetal node
<p>now you can use the shell script to create these machines.</p>
<p>in these shell. you may need to change these 2 parameters based on you env.</p>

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
                --boot network,hd,menu=on \\
                --disk path=${pool_path}/${vm_name}${i}.img,format=qcow2,size=$disk_size,bus=scsi,cache=writeback \\
                --disk path=${pool_path}/${vm_name}${i}_1.img,format=qcow2,size=$disk_size,bus=scsi,cache=writeback \\
                --disk path=${pool_path}/${vm_name}${i}_2.img,format=qcow2,size=$disk_size,bus=scsi,cache=writeback \\
                --disk path=${pool_path}/${vm_name}${i}_3.img,format=qcow2,size=$disk_size,bus=scsi,cache=writeback \\
                --network network='maas-nat',model=rtl8139 \\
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

<p>notice: The first time you execute: "apt-get install -y maas" may failed. You can execute "apt-get udpate", then install it again, it will success. But do "apt-get update" before the installation may not helpfull.</p>


<p>after you finished the installation.execute command:</p>

<pre>
root@maas:~# dpkg-reconfigure maas-region-controller
</pre>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/dpkg-reconfiguration.PNG)
<p>make sure it is the IP of maas. it will used to manage baremetal</p>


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
<p>now you can deploy it with the OS you like.And it is also ready to be used by juju.</p>

![](https://github.com/lenovo/workload-solution/blob/master/juju_maas/deploy.png)

<p>.</p>
<p>.</p>










## setp 5:install Juju
<p>installation of juju is simple, just type the command below and wait:</p>
<pre>
apt-get update -y 
apt install -y juju
</pre>

<p>now you have both juju and maas. the next step is to connect them together</p>
<p>.</p>
<p>.</p>









## setp 6:connect Juju & MAAS
<p>1.> on juju macine</p>

<pre>
root@juju:~# mkdir ~/.juju
root@juju:~# cd
root@juju:~# touch .juju/maas-clouds.yaml

#put content below into file .juju/maas-clouds.yaml
root@juju:~# cat maas-clouds.yaml
clouds:
    maas-cloud:
        type: maas
        auth-types: [oauth1]
        endpoint: http://192.168.100.4/MAAS
</pre>

<p>after edit the yaml file. now you can add the maas cloud with the CLI command</p>

<pre>
root@juju:~# juju add-cloud maas-cloud maas-clouds.yaml
</pre>

<p>and verify it with:</p>

<pre>
root@juju:~# juju clouds
Cloud        Regions  Default          Type        Description
aws               14  us-east-1        ec2         Amazon Web Services
aws-china          1  cn-north-1       ec2         Amazon China
aws-gov            1  us-gov-west-1    ec2         Amazon (USA Government)
azure             24  centralus        azure       Microsoft Azure
azure-china        2  chinaeast        azure       Microsoft Azure China
cloudsigma         5  hnl              cloudsigma  CloudSigma Cloud
google             8  us-east1         gce         Google Cloud Platform
joyent             6  eu-ams-1         joyent      Joyent Cloud
oracle             5  uscom-central-1  oracle      
rackspace          6  dfw              rackspace   Rackspace Cloud
localhost          1  localhost        lxd         LXD Container Hypervisor
maas-cloud         0                   maas        Metal As A Service

Try 'list-regions <cloud>' to see available regions.
'show-cloud <cloud>' or 'regions --format yaml <cloud>' can be used to see region endpoints.
'add-cloud' can add private clouds or private infrastructure.
Update the known public clouds with 'update-clouds'.

root@juju:~# 
</pre>

<p>2.> get the maas apikey, the command should executed on maas machine</p>

<pre>
root@maas:~# maas-region apikey --username=admin
</pre>

<p>3.> add maas credential into juju</p>

<pre>
root@juju:~# juju add-credential maas-cloud
Enter credential name: maas-cloud-creds
Using auth-type "oauth1".
Enter maas-oauth:
</pre>

<p>.</p>
<p>.</p>













## step 7: usage of juju
<p>here are some commands you may need</p>

<pre>
[cloud]
juju clouds
juju show-cloud maas-clouds


[controller]
juju bootstrap maas-cloud maas-controller
juju bootstrap --bootstrap-series=trusty maas-cloud maas-controller
juju bootstrap --bootstrap-series=xenial maas-cloud maas-controller
juju bootstrap --config default-series=centos7 maas-cloud maas-controller
juju bootstrap --bootstrap-series=centos7 --config bootstrap-timeout=900 maas-cloud maas-controller
juju controllers
juju destroy-controller maas-controller --destroy-all-models
juju switch maas-controller


[machine]
juju machines
juju add-machine
juju remove-machine 4
</pre>


