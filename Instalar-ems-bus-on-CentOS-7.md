## Install Python3 from EPEL Repository

Url: http://ask.xmodulo.com/install-python3-centos.html

0. First, install minimum necessary tools:

$ sudo yum install yum-utils 

1. The latest EPEL 7 repository offers python3 (python 3.4 to be exact)
$ sudo yum install epel-release 

2. Then install python 3.4 and its libraries using yum:
$ sudo yum install python34 

3. Install pip
$ curl -O https://bootstrap.pypa.io/get-pip.py
$ sudo /usr/bin/python3.4 get-pip.py 


## Install OpenLdap tools

openldap-clients – This contains all required LDAP client utilities
openldap – This packages contains the LDAP support libraries

$ yum install -y openldap openldap-clients




