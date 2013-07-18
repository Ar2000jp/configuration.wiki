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
Once the above steps have been complete, you're ready to initialize you vagrant vm.

```
cd /path/to/edx/configuration
vagrant up
```

This should create a new vagrant box that has the edx-platform installed on it.

To go to the LMS go to http://192.168.33.10
To go to the CMS go to http://192.168.33.10:18010
