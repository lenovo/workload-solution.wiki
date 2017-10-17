this guide is to deploy openstack on maas based on KVM enviroment.

and here is the bundle I used.

`https://github.com/lenovo/workload-solution/wiki/Use-juju-deploy-OpenStack-on-MAAS`

before you deploy the bundle. you need make sure the VM you provide based on KVM has 2 disk at least and 2 network interface at least. 

And also you have to make sure that the maas also have the same number of network interface as much as VM has. 

And you have to enable the DHCP function of MAAS, so that the maas can  distribute the IP to VM. 

--


--


Here the step to deploy openstack on MAAS

**step 1.**

you have to down the bundle instead of install it directly.

`charm-pull-source cs:bundle/openstack-base-50`

**step 2.**

you need to change the bundle.yaml

in bundle.yaml, there is a value of network config is eno2, you need change it into ens4.

**step 3.**

now you can deploy the bundle.

`juju deploy $JUJU_REPOSITORY/bundle/openstack-base-50/`

<pre>
</pre>