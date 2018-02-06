## env:<br>
ubuntu 16.04

## step1. Install docker
<pre>
apt-get install -y docker.io
</pre>

## step2. Add user into group docker
<pre>
gpasswd -a lenovo docker
</pre>

## step3. Set the environment variable
<pre>
##this command set the Path that will be used to build docker.
#change the value '/root/workspace' with your own.
echo "export export DockerBuildPath='/root/workspace'" >> ~/.bashrc


##this command set the source of 'static' folder. 
##you don't have to set this variable. only if you want to change the source with your local environment.
##change the value 'ftp://10.240.217.72/vx/static.tar.gz' with your own.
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
