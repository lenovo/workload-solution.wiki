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

docker create --name &lt;container name> &lt;image name>
docker run --name &lt;container name> &lt;image name>
docker rm  &lt;container name>
docker rmi  &lt;image name>


docker start &lt;container name>
docker stop &lt;container name>

docker commit -m &lt;'message'> &lt;container ID> &lt;image name>
docker save -o &lt;image name> &lt;image name>
docker load &lt;image name>

</pre>

