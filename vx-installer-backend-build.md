this guide is gonging to build a vx-installer backend environment.<br>

# OS:<br>
<pre>
ubuntu 16.04
</pre>

# step1
<pre>
apt-get install -y libmysqlclient-dev python-dev graphviz libgraphviz-dev graphviz-dev pkg-config libmemcached-dev zlib1g-dev libxml2-dev libxslt1-dev
</pre>
<pre>
pip install requests
</pre>

# step2 install requirement packages.
<pre>
pip install -r /root/requirement.txt
</pre>
the requirement.txt file, you can get it from below:<br>
[http://hpcgitlab.labs.lenovo.com/WSS/wss/tree/vx/backend/requirements.txt](http://hpcgitlab.labs.lenovo.com/WSS/wss/tree/vx/backend/requirements.txt)

# step3 install mysql
<pre>
apt-get install mysql-server
</pre>







# step install nginx
<pre>
apt-get install nginx
</pre>