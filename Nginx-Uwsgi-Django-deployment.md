This is about how to build a front end framework with Nginx + Uwsgi+ Django.<br>

Before the steps. I want to list the role each of these software takes.<br>
There are three roles in the framework.<br>
1.  The 1st(Nginx) is the most front of this framework. it accept the directly api request from the web browser.<br>
2.  The 2nd(uwsgi) is a middleware between the 1st and the 3rd. it is in charge of imformation exchange between them.<br>
3.  The 3rd(Django) accept the api request from the uwsgi. it was the part that real deal with the api request and give the response back to the fron end.<br>

ps:One point that we should notice is that Django can take all these three roles, as well as the uwsgi can also take over the 1st roles. But for getting the most powerful of the framework. we use one software take only one role which is also the area they are most good at.



# step1. install packages.
on centos:
<pre>
yum install -y nginx
yum install -y uwsgi
yum install -y django
yum install -y uwsgi-plugin-python
</pre>
on ubuntu:
<pre>
apt-get install -y nginx
apt-get install -y uwsgi
apt-get install -y python-django
apt-get install -y uwsgi-plugin-python
</pre>

# ste2. create a Django project for testing
<pre>
cd /var/lib
mkdir projection
cd projection
django-admin startproject HelloWorld
cd HelloWorld/HelloWorld
</pre>

## 1.edit view.py
<pre>
#!/bin/env python

from django.http import HttpResponse
 
def hello(request):
    return HttpResponse("Hello world ! ")
</pre>

## 2.edit urls.py
<pre>
from django.conf.urls import include, url
from django.contrib import admin
from . import view

urlpatterns = [
    url(r'^admin/', include(admin.site.urls)),
    url(r'^hello/', view.hello),
]
</pre>

## 3.start project
<pre>
cd ..
./manage.py runserver 0.0.0.0:8000
</pre>

## 4.open the gui at web browser：
http://127.0.0.1:8000/hello





# step3. connect the uwsgi and Django for testing.
## 1.cmd mode to start uwsgi:
<pre>
uwsgi --plugin python --http-socket :8080 --chdir /var/lib/projection/HelloWorld/ --wsgi-file HelloWorld/wsgi.py --master --processes 4 --threads 2
</pre>

## 2.ini mode to start uwsgi
<pre>
cd /var/lib/projection/
mkdir script
cd script
vim uwsgi.ini
</pre>
<pre>
[uwsgi]
plugins = python
http-socket = 0.0.0.0:8080
chdir = /var/lib/projection/HelloWorld/
wsgi-file = HelloWorld/wsgi.py  
master = true  
progress = 2  
threads = 2
</pre>
## 3.execute the ini file
<pre>
uwsgi --ini uwsgi.ini
</pre>
## 4.open the gui with web browser：
http://127.0.0.1:8080/hello







# step4. test nginx：
## 1.edit the config file
most time is to modify the port parameter，if you need.
<pre>
vim /etc/nginx/nginx.conf
    server {
        listen       80 default_server;
        listen       [::]:80 default_server;
        server_name  _;
        root         /usr/share/nginx/html;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;

        location / {
        }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
</pre>

## 2.start nginx
<pre>
systemctl restart nginx.service
</pre>
## 3.open the gui with web browser：
http://127.0.0.1:80/hello


# step5. real work，connect Nginx + Uwsgi + Django to build a real framework

## 1.edit uwsgi
change the parameter `http-socket` into `socket`.<br>
`http-socket` is used for web browser to connect the uwsgi directly<br>
`socket` is used for connection between nginx and uwsgi.<br>

<pre>
vim uwsgi.ini
</pre>
</pre>
<pre>
[uwsgi]
daemonize = /var/log/uwsgi.log
plugins = python
socket = 0.0.0.0:8080
chdir = /var/lib/projection/HelloWorld/
wsgi-file = HelloWorld/wsgi.py  
master = true  
progress = 2  
threads = 2
</pre>

## 2. edit nginx.conf
<pre>
server {
        listen       80 default_server;
        listen       [::]:80 default_server;
        server_name  _;
        root         /usr/share/nginx/html;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;

        location / {
            include uwsgi_params;
            #uwsgi_pass unix:/opt/proj/script/uwsgi.sock;
            uwsgi_pass 127.0.0.1:8080;
            uwsgi_connect_timeout 2;
            uwsgi_param UWSGI_CHDIR /var/lib/projection/HelloWorld/;
            uwsgi_param UWSGI_SCRIPT HelloWorld.wsgi;
        }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
    }
</pre>

## 3.start uwsgi
<pre>
uwsgi --ini uwsgi.ini
</pre>
## 4.restart nginx
<pre>
systemctl restart nginx
</pre>
