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

## 3. schedulers

## 4. builders

## 5. services

## 6. factory

# step of buildbot master configuration:

# step of buildbot worker configuration:
