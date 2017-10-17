this guide is to deploy openstack on maas based on KVM enviroment.

and here is the bundle I used.

`https://github.com/lenovo/workload-solution/wiki/Use-juju-deploy-OpenStack-on-MAAS`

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