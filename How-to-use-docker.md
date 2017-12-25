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
## Container:
<pre>
docker ps -a
docker create  -i -t -p80:80 --name &lt;container name> &lt;image name>          #create container
docker run -d -p80:80 --name &lt;container name> &lt;image name>                 #create and run the container with daemon mode
docker run -i -t -d -p80:80 --name &lt;container name> &lt;image name>              #create and run the container with interactive mode
docker rename &lt;container name> &lt;new name>                                  #rename a container

docker rm  &lt;container name>                                 #delete container

docker inspect  &lt;container name>                            #output info of the container

docker start &lt;container name>                               #start a container
docker stop &lt;container name>                                #stop a container

docker export -o &lt;container file> &lt;container ID>            #export a container
docker import &lt;container file>                              #import a container

docker execute &lt;container name> &lt;command>                   #execute command in docker 
docker attach -i &lt;container name>                           #go into the container, then you can use it in interactive mode
</pre>


## Image:
<pre>
docker images
docker commit -m &lt;'message'> &lt;container ID> &lt;REPOSITORY:TAG>    #commit the changes into the base image to create a new image
docker save -o &lt;image file> &lt;image ID>                          #save the image into a image file
docker load -i &lt;image file>                                     #load the image from a image file

docker rmi  &lt;image name>                                        #delete image

docker tag &lt;image ID> &lt;REPOSITORY:TAG>                          #rename the images

</pre>

## Data volume:
<pre>
docker volume create --name test_volume              #create a data volume
docker volume ls                                     #list data volume
docker volume inspect test_volume                    #show the info of data volume
docker volume rm test_volume                         #delete a data volume
docker create -ti -v &lt;path in host>:&lt;path in container>:ro -v &lt;volume name>:&lt;path in container>:ro --name &lt;container name> &lt;image name>      #mount the data volume into the container,ro means read only
 eg: docker create -ti -v /root:/volumes/volume2:ro -v volume1:/volumes/volume1 --name test_container ubuntu
</pre>
