## env:<br>
ubuntu 16.04<br>
Let's say we have a user in ubuntu named "**lenovo**"<br>
So, if your username is not "**lenovo**", you should change the username into yours in commands below. 


## step1. Install docker
<pre>
apt-get install -y docker.io
</pre>

## step2. Add user into group docker
change "lenovo" into you own username<br>
one point we should notice: If the environment is CentOS. then there will not have the group docker.
in that case. we should add user into group **root** instead.
<pre>
gpasswd -a lenovo docker
</pre>
then, you need to logout the system and then login again before you execute the next step

## step3. Set the environment variable
this command set the Path that will be used to build docker<br>
change the value '/home/lenovo/tmp' with your own.
<pre>
echo "export export DockerBuildPath='/home/lenovo/tmp'" >> ~/.bashrc
</pre>


this command set the source of 'static' folder. <br>
you don't have to set this variable. only if you want to change the source with your local environment.<br>
change the value 'ftp://10.240.217.72/vx/static.tar.gz' with your own.<br>
<pre>
echo "export staticFtpPath='ftp://10.240.217.72/vx/static.tar.gz'" >> ~/.bashrc
or
echo "export staticFtpPath='http://10.240.217.72/vx/static.tar.gz'" >> ~/.bashrc
</pre>

## step4. Enable the environment variable
<pre>
source ~/.bashrc
</pre>

## step5. Get the source code
<pre>
git clone --branch vx git@hpcgitlab.labs.lenovo.com:WSS/wss.git
</pre>

## step6. Start to build container
<pre>
cd wss/
./DockerStart.sh
</pre>
