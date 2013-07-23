The edx platform can be run as a vagrant image for local development and testing.  In order to setup your environment to use vagrant follow the directions below.

#### Install Vagrant

http://docs.vagrantup.com/v2/installation/index.html

#### Install VirtualBox

https://www.virtualbox.org/wiki/Downloads

#### Install Ansible
```
pip install ansible
```

#### Make a vagrant box
Once the above steps have been complete, you're ready to initialize you vagrant vm.  Currently we have two different variations of boxes you can build.  One with just edx-platform on it, called `shortstack` and one with most of the edx stack called `fullstack`.  Both vagrant configurations are under the vagrant directory of this repository.

```
cd /path/to/edx/configuration/vagrant/{shortstack,fullstack}
vagrant up
```

This should create a new vagrant box for the stack type you chose above.

To go to the LMS go to http://192.168.33.10
To go to the CMS go to http://192.168.33.10:18010
