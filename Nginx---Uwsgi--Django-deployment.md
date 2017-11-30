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
apt-get install -y django
apt-get install -y uwsgi-plugin-python
</pre>