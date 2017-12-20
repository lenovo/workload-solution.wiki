# install:
in centos:
<pre>
yum -y install docker
</pre>
in ubuntu:
<pre>
apt-get install docker.io
</pre>

# command list:
<pre>
docker ps -a
docker images

docker create --name <container name> <image>
docker run --name <container name> <image>

docker start <container name>
docker stop <container name>

docker commit <-m 'message'> <container ID> <image name>

</pre>

