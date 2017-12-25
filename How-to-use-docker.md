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



docker create --name &lt;container name> &lt;image name>          #create container
docker run -d --name &lt;container name> &lt;image name>          #create and run the container with daemon mode
docker run -i -t --name &lt;container name> &lt;image name>       #create and run the container with interactive mode
docker rename &lt;container name> &lt;new name>                   #rename a container

docker rm  &lt;container name>                                 #delete container
docker rmi  &lt;image name>                                    #delete image

docker inspect  &lt;container name>                            #output info of the container

docker start &lt;container name>                               #start a container
docker stop &lt;container name>                                #stop a container

docker export -o &lt;container file> &lt;container ID>            #export a container
docker import &lt;container file>                              #import a container



docker commit -m &lt;'message'> &lt;container ID> &lt;REPOSITORY:TAG>    #commit the changes into the base image to create a new image
docker save -o &lt;image file> &lt;image ID>                      #save the image into a image file
docker load -i &lt;image file>                                 #load the image from a image file

docker tag &lt;image ID> &lt;REPOSITORY:TAG>                      #rename the images

docker execute &lt;docker name> &lt;command>                      #execute command in docker 
docker attach -i &lt;docker name>                              #go into the container, then you can use it in interactive mode


</pre>

