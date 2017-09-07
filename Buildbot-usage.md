# Buildbot usage
this the page will show how to use buildbot to build the CI env

We plan to use buildbot to build the CI.

The environment used to install buildbot will be CentOS7.3 1611


## Install master:
<pre>
yum install -y gcc python-devel python-pip
pip install --upgrade pip
pip install twisted==14.0.1
pip install buildbot buildbot-www buildbot-grid-view buildbot-waterfall_view buildbot-console_view
</pre>

## Install worker(aka agent):
<pre>
pip install buildbot-worker
</pre>

## create mater
<pre>
mv master.cfg.sample master.cfg
buildbot create-master master_test
buildbot start master_test
</pre>

## create worker
<pre>
buildbot-worker create-worker worker-test MASTER-HOST:PORT NAME PASSWD
buildbot-worker start worker
</pre>