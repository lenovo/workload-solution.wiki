The enviroment of CI is build on Ubuntu 16.04(Xenial).<br><br>
So if you want to build it on the CentOS7. there are only slightly difference between them on the stage of buildbot installation. You can read this [WIKI](https://github.com/lenovo/workload-solution/wiki/Buildbot-usage) as a reference.<br>
The rest part of them are the same. <br><br>

before we start to list the steps. We should understand some conceptions of the buildbot and what the relations between them first.<br>
# 0. conceptions of buildbot:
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



# 1. env
<pre>
Ubuntu 16.04
</pre>

# 2. install & config a buildbot master
## step1. config the system
<pre>
root@localhost:~# echo "10.240.36.25 hpcgitlab.labs.lenovo.com" >> /etc/hosts
root@localhost:~# sed -i 's/^#.*StrictHostKeyChecking.*ask/    StrictHostKeyChecking no/g' /etc/ssh/ssh_config
</pre>

## step2. install packages needed
<pre>
root@localhost:~# apt-get install -y gcc python python-dev python-pip python-openssl git
root@localhost:~# pip install -U pip
root@localhost:~# pip install virtualenv
</pre>

## step3. create user buildbot
<pre>
root@localhost:~# adduser buildbot
root@localhost:~# su - buildbot
	
buildbot@localhost:~$ ssh-keygen -N '' -f /home/buildbot/.ssh/id_rsa
buildbot@localhost:~$ cat .ssh/id_rsa.pub 
#add this ssh-key into gitlab.
</pre>

## step4. create a virtual environment
<pre>
buildbot@localhost:~$ mkdir workspace;cd workspace
	 
buildbot@localhost:~/workspace$ virtualenv --no-site-packages venv_buildbot
buildbot@localhost:~/workspace$ source venv_buildbot/bin/activate
</pre>

## step5. install buildbot
<pre>
(venv_buildbot) buildbot@localhost:~/workspace$ pip install virtualenv twisted buildbot buildbot-www buildbot-grid-view buildbot-waterfall_view buildbot-console_view
(venv_buildbot) buildbot@localhost:~/workspace$ pip install 'buildbot[tls]'
</pre>

## step6. create & start a buildbot master
<pre>
(venv_buildbot) buildbot@localhost:~/workspace$ buildbot create-master buildbot-master
(venv_buildbot) buildbot@localhost:~/workspace$ git clone git@hpcgitlab.labs.lenovo.com:WSS/buildbot.git
(venv_buildbot) buildbot@localhost:~/workspace$ cp buildbot/master/* buildbot-master/
#edit buildbot-master/master.cfg file, and change the value of c['buildbotURL'] = "http://10.243.10.125:8010/" into your own IP value
	
(venv_buildbot) buildbot@localhost:~/workspace$ buildbot start  buildbot-master
</pre>


# 3. install & config a buildbot worker
## step1. install buildbot-worker
<pre>
(venv_buildbot) buildbot@localhost:~/workspace$ pip install buildbot-worker
</pre>

## step2. create & config buildbot workers
<pre>
(venv_buildbot) buildbot@localhost:~/workspace$ buildbot-worker create-worker worker-vx 127.0.0.1:9989 vx_installer Passw0rd
#edit the ./worker-vx/info/admin and ./worker-vx/info/host if you need. the content in this file will show up in the page. 

(venv_buildbot) buildbot@localhost:~/workspace$ buildbot-worker create-worker worker-uhm 127.0.0.1:9989 uhm Passw0rd
#edit the ./worker-uhm/info/admin and ./worker-uhm/info/host if you need. the content in this file will show up in the page. 
</pre>


## step3. config the buildbot workers for vx
https://github.com/lenovo/workload-solution/wiki/build-vx-in-docker-environment

## step2. start buildbot workers
<pre>
(venv_buildbot) buildbot@localhost:~/workspace$ bbuildbot-worker start worker-vx/
(venv_buildbot) buildbot@localhost:~/workspace$ bbuildbot-worker start worker-uhm/
</pre>