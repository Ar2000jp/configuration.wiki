These are installation instructions for the [edX Production Stack](https://github.com/edx/configuration/wiki/edX-Production-Stack) using a Vagrant image and Virtualbox. For other Production Stack installation instructions, see [here](https://github.com/edx/configuration/wiki/edX-Production-Stack).

* Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) >= 4.3.12
* Install [Vagrant](https://github.com/edx/configuration/wiki/Installing-Vagrant) >= 1.5.3
* Download the Vagrantfile and create the Vagrant instance:
```
mkdir fullstack
cd fullstack
curl -L https://raw.githubusercontent.com/edx/configuration/master/vagrant/release/fullstack/Vagrantfile > Vagrantfile
vagrant plugin install vagrant-hostsupdater
vagrant up
```

 * Note: The first time you create the virtual machine (VM) instance, Vagrant will download the base box, which is about 2GB.
If you destroy and recreate the VM, Vagrant will re-use the box it downloaded.

Default username/password: vagrant/vagrant

Once the VM is running, you can access the LMS and Studio at these URLS:

* LMS: http://192.168.33.10/
* Studio: http://192.168.33.10:18010/

The basic auth user and password are both set to "edx"

The default login is user: staff@example.com password: edx

*See [edX-Managing-the-Production-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Production-Stack) for how to manage and update the server once it is running*