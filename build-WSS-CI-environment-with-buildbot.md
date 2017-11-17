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
scheduler defined how to triger builders to do the work.<br>
e.g.:<br>
`schedulers.SingleBranchScheduler` will accept the source change as a triger.<br>
`schedulers.ForceScheduler` will show you a button as a triger.<br>

## 4. builders
A configuration of master.<br>


## 5. factory
A configuration of master.<br>


## 6. services
A configuration of master.<br>


# step of buildbot master configuration:


# step of buildbot worker configuration:

