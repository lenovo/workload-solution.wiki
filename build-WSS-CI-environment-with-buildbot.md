The enviroment of CI is build on Ubuntu 16.04(Xenial).<br><br>
So if you want to build it on the CentOS7. there are only slightly difference between them on the stage of buildbot installation. You can read this [WIKI](https://github.com/lenovo/workload-solution/wiki/Buildbot-usage) as a reference.<br>
The rest part of them are the same. <br><br>

before we start to list the steps. We should understand some conceptions of the buildbot and what the relations between them first.<br>
# conceptions of buildbot:
## 1. master & worker
Master and worker are the server and agent of buildbot.<br>
They can be installed on diferent hosts.<br>
The master will be in charge of when and what the work should be done by the worker.<br>
The worker just need to connect to the master and execute the work send by the master<br>
One master can have many workers. and these workers can do different work at the same time.<br>

## 2. change_source
A configuration of master.<br>

This configuration can monitor the source change on the git repo. and triger the schedulers.<br>

## 3. schedulers
A configuration of master.<br>

Scheduler defined how to triger builders to do work.<br>
e.g.:<br>
`schedulers.SingleBranchScheduler` will accept the source change as a triger.<br>
`schedulers.ForceScheduler` will show you a button as a triger.<br>

Scheduler has parameter `builderNames` to identify which specify builder will follow this scheduler to do work.<br>
So, one builder can have many schedulers.<br>
Different builders can have the same scheduler.<br>


## 4. factory
A configuration of master.<br>

The factory defines what the work is.<br>
it's a set of steps.<br>

## 5. builders
A configuration of master.<br>

Builder has parameter `factory`  to define which factory this builder should use(which means what the work should be send to worker).<br>
Builder has parameter `workernames`  to define which worker will receive and execute this work.<br>


## 6. services
A configuration of master.<br>


# step of buildbot master configuration:
## 1. installation
<pre>
yum install -y gcc python-devel python-pip
pip install --upgrade pip
pip install twisted
pip install buildbot buildbot-www buildbot-grid-view buildbot-waterfall_view buildbot-console_view
</pre>
## 2. create folder:
<pre>
cd /root
mkdir workspace
</pre>

## 3. create master:
<pre>
buildbot create-master master_wss
</pre>

## 4. replace master configfile
download files from here：<br>
http://hpcgitlab.labs.lenovo.com/WSS/buildbot.git

## 5. start buildbot master
<pre>
buildbot start master_wss
</pre>

## 6. make the buildbot master auto start on reboot.
vim /etc/rc.local

<pre>
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

echo "haha" > /root/hello.txt
export VIRTUAL_ENV="/usr/"
buildbot start /root/workspace/master_wss > /root/buildbot_master_start.log
#exit 0
</pre>


# step of buildbot worker configuration:
## 1. installation
<pre>
pip install buildbot-worker
</pre>

## 2. create folder:
<pre>
cd /root
mkdir workspace
</pre>

## 3. create worker:
you need modify the IP parameter below based on you own environment.
<pre>
buildbot-worker create-worker worker-uhm 192.168.0.110:9989 uhm Passw0rd
buildbot-worker create-worker worker-vx_installer 192.168.0.110:9989 vx_installer Passw0rd
</pre>

## 4. replace worker configfile
download files from here：<br>
http://hpcgitlab.labs.lenovo.com/WSS/buildbot.git

## 5. start buildbot worker
<pre>
buildbot-worker start worker-uhm
buildbot-worker start worker-vx_installer
</pre>

## 6. preinstall packages
there are some packages you may need install before the first time you execute the CI builder.
<pre>
pip install pyyaml
</pre>