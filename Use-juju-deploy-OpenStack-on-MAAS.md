this guide is to deploy openstack on maas based on KVM enviroment.

and here is the bundle I used.<br>
<pre>
https://github.com/lenovo/workload-solution/wiki/Use-juju-deploy-OpenStack-on-MAAS
</pre>
<br>
before you deploy the bundle. you need make sure the VM you provide based on KVM has 2 disk at least and 2 network interface at least. 
<br>
And also you have to make sure that the maas also have the same number of network interface as much as VM has. 
<br>
And you have to enable the DHCP function of MAAS, so that the maas can  distribute the IP to VM. 

<br>
<br>
<br>

# Here the step to deploy openstack on MAAS

**step 1.**

you have to down the bundle instead of install it directly.

<pre>
charm-pull-source cs:bundle/openstack-base-50
</pre>

**step 2.**

you need to change the bundle.yaml

in bundle.yaml, there is a value of network config is eno2, you need change it into ens4.<br>

here's reason why I change the eno2 into ens4:<br>
_may be it is because the bare metal platform I used are MAAS&KVM._<br>
_Any time when I start an VM node by MAAS, No matter what type of network interface I choose(virtio, e1000, rtl8139),_<br>
_when you access the VM node, you always get ens4 instead of eno2. So that's why this step is needed._<br>
_otherwise, you will faile to deploy this bundle finally._<br>


**step 3.**

now you can deploy the bundle.

<pre>
juju deploy $JUJU_REPOSITORY/bundle/openstack-base-50/
</pre>

<br>
<br>
<br>

# connect the juju and openstack.
first of all, the default usename and password of openstack deployd on Juju is **admin/openstack** which took me a while to figure it out.

**step 1.**
use juju command to find the website of keystone.<br>
<pre>
juju status`
</pre>

and you will get the info like this<br>
<pre>
keystone/0*               active    idle   3/lxd/1  192.168.37.142  5000/tcp           Unit is ready
</pre><br>

**step 2.**<br>
then you have to use cmd `curl ` to send the resetAPI of keystone to get the unscope token of openstack<br>
<pre>
curl -d '{"auth": {"passwordCredentials":{"username":"admin","password":"openstack"}}}' -H 'Content-type: application/json' http://192.168.37.142:5000/v2.0/tokens | python -m json.tool
</pre>
and you will get this:
<pre>
 % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   455  100   378  100    77    899    183 --:--:-- --:--:-- --:--:--   897
{
    "access": {
        "metadata": {
            "is_admin": 0,
            "roles": []
        },
        "serviceCatalog": [],
        "token": {
            "audit_ids": [
                "uHD9jmkASUedcEbufOHr7w"
            ],
            "expires": "2017-10-26T14:12:44.000000Z",
            "id": "3988c12bb17f43bfab64cf9782d346f5",
            "issued_at": "2017-10-26T13:12:44.000000Z"
        },
        "user": {
            "id": "c0e1d4f973394cdb9214a89dcc8d1451",
            "name": "admin",
            "roles": [],
            "roles_links": [],
            "username": "admin"
        }
    }
}
</pre>
remember this: **"id": "3988c12bb17f43bfab64cf9782d346f5"** , this is unscope token, and you have to use it on the next step<br><br><br>

**step 3.**<br>
now you have to use cmd `curl ` to send the resetAPI of keystone to get the scope token of openstack by using the unscope token<br>
<pre>
curl -d '{"auth":{"tenantName":"admin","token":{"id":"3988c12bb17f43bfab64cf9782d346f5"}}}' -H 'Content-type: application/json' http://192.168.37.142:5000/v2.0/tokens | python -m json.tool
</pre>
you will get this:
<pre>
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  3279  100  3198  100    81  15483    392 --:--:-- --:--:-- --:--:-- 15449
{
    "access": {
        "metadata": {
            "is_admin": 0,
            "roles": [
                "9fe2ff9ee4384b1894a90878d3e92bab",
                "8dbaf5ca683c4ed38d4226f15016741e"
            ]
        },
        "serviceCatalog": [
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.138:8774/v2/600ff634079048ff9c2979569d418fd1",
                        "id": "3dcc5f11478c40bea0970673f0b12c17",
                        "internalURL": "http://192.168.37.138:8774/v2/600ff634079048ff9c2979569d418fd1",
                        "publicURL": "http://192.168.37.138:8774/v2/600ff634079048ff9c2979569d418fd1",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "nova",
                "type": "compute"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.141:9696",
                        "id": "0223057926a14f3a84a9da7a62477147",
                        "internalURL": "http://192.168.37.141:9696",
                        "publicURL": "http://192.168.37.141:9696",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "neutron",
                "type": "network"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.140:8776/v2/600ff634079048ff9c2979569d418fd1",
                        "id": "46676765eae346bc8d4000fb7f166a1d",
                        "internalURL": "http://192.168.37.140:8776/v2/600ff634079048ff9c2979569d418fd1",
                        "publicURL": "http://192.168.37.140:8776/v2/600ff634079048ff9c2979569d418fd1",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "cinderv2",
                "type": "volumev2"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.140:8776/v3/600ff634079048ff9c2979569d418fd1",
                        "id": "07beeb9a877d46d6b441915a1bf95acb",
                        "internalURL": "http://192.168.37.140:8776/v3/600ff634079048ff9c2979569d418fd1",
                        "publicURL": "http://192.168.37.140:8776/v3/600ff634079048ff9c2979569d418fd1",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "cinderv3",
                "type": "volumev3"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.139:9292",
                        "id": "09498377341444249c3cc9594d1c98cf",
                        "internalURL": "http://192.168.37.139:9292",
                        "publicURL": "http://192.168.37.139:9292",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "glance",
                "type": "image"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.136:80/swift",
                        "id": "670837973ed04ee494e7bb21cb777199",
                        "internalURL": "http://192.168.37.136:80/swift/v1",
                        "publicURL": "http://192.168.37.136:80/swift/v1",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "swift",
                "type": "object-store"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.138:8778",
                        "id": "3b07eb19dab94f388dc58d5a8efcbbef",
                        "internalURL": "http://192.168.37.138:8778",
                        "publicURL": "http://192.168.37.138:8778",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "placement",
                "type": "placement"
            },
            {
                "endpoints": [
                    {
                        "adminURL": "http://192.168.37.142:35357/v2.0",
                        "id": "285e80be90f04188ae46bce6de18803d",
                        "internalURL": "http://192.168.37.142:5000/v2.0",
                        "publicURL": "http://192.168.37.142:5000/v2.0",
                        "region": "RegionOne"
                    }
                ],
                "endpoints_links": [],
                "name": "keystone",
                "type": "identity"
            }
        ],
        "token": {
            "audit_ids": [
                "GilcxIDIRregAXjT1hNSpw",
                "uHD9jmkASUedcEbufOHr7w"
            ],
            "expires": "2017-10-26T14:12:44.000000Z",
            "id": "fcfdd73f60e24b8485a73b487da1d443",
            "issued_at": "2017-10-26T13:23:12.000000Z",
            "tenant": {
                "description": "Created by Juju",
                "enabled": true,
                "id": "600ff634079048ff9c2979569d418fd1",
                "name": "admin"
            }
        },
        "user": {
            "id": "c0e1d4f973394cdb9214a89dcc8d1451",
            "name": "admin",
            "roles": [
                {
                    "name": "_member_"
                },
                {
                    "name": "Admin"
                }
            ],
            "roles_links": [],
            "username": "admin"
        }
    }
}
</pre>
now you get the region name of each endpoint: **RegionOne**<br>

**step 4.**<br>
now we can config the yaml file to add openstack cloud to Juju:
<pre>
mkdir ~/.juju
cd ~/.juju
vim openstack.yaml

#here the content of openstack.yaml file:
clouds:
    myopenstack:
      type: openstack
      auth-types: [userpass]
      regions:
        RegionOne:
          endpoint: http://192.168.37.142:5000/v2.0
</pre>

**step 5.**<br>
add openstack into Juju clouds
<pre>
juju add-cloud myopenstack ./openstack.yaml
</pre>

**step 6.**<br>
use the command you can see you have add the openstack into Juju successfully.
<pre>
juj uclouds
</pre>
<pre>
Cloud        Regions  Default          Type        Description
aws               14  us-east-1        ec2         Amazon Web Services
aws-china          1  cn-north-1       ec2         Amazon China
aws-gov            1  us-gov-west-1    ec2         Amazon (USA Government)
azure             26  centralus        azure       Microsoft Azure
azure-china        2  chinaeast        azure       Microsoft Azure China
cloudsigma         5  hnl              cloudsigma  CloudSigma Cloud
google             8  us-east1         gce         Google Cloud Platform
joyent             6  eu-ams-1         joyent      Joyent Cloud
oracle             5  uscom-central-1  oracle      
rackspace          6  dfw              rackspace   Rackspace Cloud
localhost          1  localhost        lxd         LXD Container Hypervisor
maas-cloud         0                   maas        Metal As A Service
myopenstack        1  RegionOne        openstack   Openstack Cloud
thinkcloud         1  RegionOne        openstack   Openstack Cloud
</pre>

**step 7.**<br>
after you have add the openstack successfully. you have to add credential of openstack into juju.
<pre>
juju add-credential myopenstack
</pre>
<pre>
Enter credential name: myopenstack
A credential with that name already exists.

Replace the existing credential? (y/N): y
Using auth-type "userpass".
Enter username: admin
Enter password: 
Enter tenant-name: admin        
Enter domain-name: 
Credentials added for cloud myopenstack.
</pre>