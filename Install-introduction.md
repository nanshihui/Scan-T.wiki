# Linux
## Prepare the environment
``` bash
apt-get update 
apt-get install -y nmap
apt-get install -y libjson-c-dev libjson-c2  libjson0 libjson0-dev
apt-get install -y redis-server zmap libffi-dev libssl-dev python-pip libmysqlclient-dev
apt-get install -y wget unzip
apt-get install mysql-server
```
## Get the code
``` bash
wget https://github.com/nanshihui/toolforspider/archive/master.zip
unzip master.zip 
cd toolforspider-master/

```
## Install package
``` bash
pip install MySQL-python
pip install BeautifulSoup==3.2.1
pip install beautifulsoup4==4.4.1
pip install Django==1.9
pip install python-nmap==0.5.0.post1
pip install DBUtils==1.1
pip install paramiko==1.16.0
pip install ruamel.ordereddict==0.4.9
pip install scapy==2.3.2
pip install scapy-http==1.7
pip install objgraph==2.0.1
pip install pycrypto==2.6.1
pip install dozer
pip install faulthandler
pip install apscheduler

```
## Set the mysql config
### create table
``` bash
mysql -uroot -p -e 'create database datap'
``` 

### change password
change you sql password in spidermanage/spidertool/config.py
### import the data structure
``` bash
mysql -uroot -p datap -e 'source /toolforspider-master/spidermanage/sqldata/Dump20160331.sql'
``` 
### add your username
add your username and password in usertable
## Add css file
* PATH:/toolforspider-master/spidermanage/common_static/nmaptool/css/bootstrap/ 

create floder named lib and download css below 
``` bash
http://cine9deabril.com.br/fn/jquery/jquery-ui-1.10.2.custom/css/custom-theme/jquery-ui-1.10.2.custom.css
https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.6.3/css/font-awesome.css
``` 
## Add logfile
``` bash
mkdir spidermanage/lib/
touch spidermanage/lib/__init__.py
``` 
add the following code to spidermanage/lib/logger.py 
``` bash
def initLog(a,b,c):
    pass
``` 
## Start
``` bash
python spidermanage/manage.py runserver 0.0.0.0:80
``` 