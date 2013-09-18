# About 

This repo holds the scripts used to set up and operate the edX
platform.

* **Ansible** -- takes raw compute resources and configures them so they
   can run edX services.  

* **Fabric** -- release software to your cluster.  There is thought that
  someday it might make sense to recode this in ansible, to reduce the
  number of tools and overall complexity, but that's not underway as of
  June 2013.

* **CloudFormation** -- provision and set up the set of services you
  need to host the edX stack with Amazon Web Services.  A lot of the
  Amazon alphabet soup is brought to the party:
    * Servers (EC2)
    * Network access control, NAT, and policy (VPC)
    * Primary Student Database in MySQL (RDS)
    * Load Balancers (ELB)
    * Memcache (ElastiCache)


* [Coding conventions](https://github.com/edx/configuration/wiki/Ansible-Coding-Conventions)
* [Stanford notes](https://github.com/edx/configuration/wiki/Stanford-Notes)
* [AWS Installation Notes](https://github.com/edx/configuration/wiki/AWS-Installation)
* [Vagrant Installation Notes](https://github.com/edx/configuration/wiki/Vagrant-Installation-Notes)

## Where to get more info

* The Mailing list 'edx-code' on googlegroups.
* The IRC is '#edx-code' on freenode.
* The FAQ is in this wiki.

## Installation 

There are two types of configurations that are commonly used for edX deployemnts, the *fullstack* and the *shortstack*

The ***shortstack*** configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)

The ***fullstack*** configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)
* Xqueue / Xserver (run student code submissions)
* Forums / elasticsearch / ruby (discussion forums)


### Installing edX using a pre-built Vagrant image

* Install VirtualBox >= 4.2.12 and Vagrant >= 1.3.1
* Run vagrant init
```
# for the minimal edX stack (md5sum f6fe504b2fbc843dd0f45ccab1828495)
vagrant init edx https://s3.amazonaws.com/edx-static/vagrant-images/20130912-shortstack.box
# for the full edX stack (md5sum 4cf7dacd08b9578cfbf8c694c5eefd32) 
vagrant init edx https://s3.amazonaws.com/edx-static/vagrant-images/20130912-fullstack.box
```
* In the Vagrantfile that's created uncomment the line `config.vm.network :private_network, ip: "192.168.33.10"`
* Run `vagrant up` to launch the server

After installation connect your web browser to the following ports:
* LMS - 80
* Studio - 18010


### Installing edX on a single Ubuntu 12.04 virtual machine with Vagrant

*If you have any problem installing or starting the VM with Vagrant, first check that you have the required versions of '''VirtualBox (4.2.12)''' and '''Vagrant (1.3.1 or later)'''.*

* On the workstation that has vagrant installed, install ansible:
```
sudo pip install ansible markupsafe
```
* Clone the configuration repo
```
git clone -b release https://github.com/edx/configuration
```
* Run "vagrant up" for the "shortstack" playbook
```
cd configuration/vagrant/shortstack
vagrant up
```
* Run "vagrant up" for the "fullstack" playbook *(optional)*
```
cd configuration/vagrant/fullstack
vagrant up
```

After installation connect your web browser to the following ports:

* LMS - 80
* Studio - 18010

### Installing edX on a single Ubuntu 12.04 (Precise) server

***WARNING***: These instructions will potentially destroy the server they are run on, you should only do them on a virtual machine. 

* Launch an Ubuntu 12.04 server and login to it as a user that has full sudo privileges

* Make sure you have pip and git installed:
```
sudo apt-get install -y python-pip git-core
```

* Make sure you have build-essential and python-dev installed:
```
sudo apt-get install -y build-essential python-dev
```

* On the new server, install ansible:
```
sudo pip install ansible==1.2.3 markupsafe
```
* Using ansible, clone the configuration repo to a temporary directory
```
sudo ansible all -c local -i "localhost," --limit "localhost:127.0.0.1"  \
-m git -a "repo=https://github.com/edx/configuration dest=/var/tmp/configuration version=release"
```
* Run the edx_sandbox.yml playbook in the configuration/playbooks directory
```

cd /var/tmp/configuration/playbooks

sudo ansible-playbook -c local --limit "localhost:127.0.0.1" \
./edx_sandbox.yml -i "localhost,"

```

After installation connect your web browser to the following ports:

* LMS - 80
* Studio - 18010


#### Overriding default web ports

You may want to override the default ports for Studio and lms-preview if you are setting up subdomains to connect to your sandbox.  By default nginx will forward studio.* to the studio gunicorn process.

Example where preview.example.com, example.com and studio.example.com all point to the same server.

```
cd /var/tmp/configuration/playbooks

ansible-playbook -c local --limit "localhost:127.0.0.1" /var/tmp/configuration/playbooks/edx_sandbox.yml \
-i "localhost," -e 'cms_nginx_port=80  lms_preview_nginx_port=80  c_lms_base=example.com \
c_preview_lms_base=preview.example.com'
```