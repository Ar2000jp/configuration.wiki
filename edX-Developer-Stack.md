The edX *devstack* is a Vagrant instance designed for local development.  The instance:

* Uses the same system requirements as production.  This allows developers to discover and fix system configuration issues early in development.
* Simplifies certain production settings to make development more convenient.  For example, it disables **nginx** and **gunicorn** in favor of **runserver** for Django development.

The *devstack* instance is designed to run code and tests, but you can do most development in the host environment:

* Git repositories are shared with the host system, so you can use your preferred text editor/IDE.
* You can load pages served by the running Vagrant instance.

The *devstack* configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)
* Forums / elasticsearch / ruby (discussion forums)

# Pre-Requisites

Before installing and using the edX Developer Stack, you should:

* Understand basic terminal usage: see [this introduction](http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line) to the Mac OS X terminal.
* Install Python and pip.  If you are using Mac OS X, we recommend these instructions: [Installing Python on Mac OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)
* **Recommended**: Create a Python virtualenv for configuration repo dependencies.  See [the virtualenv docs](http://docs.python-guide.org/en/latest/dev/virtualenvs/) for instructions.
* Understand Vagrant commands: see [the Vagrant "Getting Started" guide](http://docs.vagrantup.com/v2/getting-started/index.html) for a quick introduction.

# Installing the edX Developer Stack

* Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) >= 4.2.12
* Install [Vagrant >= 1.3.4](https://github.com/edx/configuration/wiki/Installing-Vagrant)
* Install the ``vagrant-hostsupdater`` plugin:
```
    vagrant plugin install vagrant-hostsupdater
```
* **OPTIONAL** - set the `VAGRANT_MOUNT_BASE` env var which sets the base dir for the edx-platform and cs_comments_service.  By default it will be wherever you run `vagrant up`.  *Example: export VAGRANT_MOUNT_BASE=/var/tmp*

* Clone the configuration repository:
```
git clone https://github.com/edx/configuration
```
* If you haven't already, create and activate a Python virtualenv for the configuration requirements.  See [the virtualenv docs](http://docs.python-guide.org/en/latest/dev/virtualenvs/) for instructions.
* Install the configuration repo requirements
```
cd configuration
pip install -r requirements.txt
```
* Create the Vagrant instance:
```
cd configuration/vagrant/release/dosa/devstack
vagrant up
```

 * Note: The first time you create the virtual machine (VM) instance, Vagrant will download the base box, which is about 2GB.
If you destroy and recreate the VM, Vagrant will re-use the box it downloaded.

 * After the VM is booted up, it mounts the shared folders so they can be accessed by both your host system and the virtual system. When it gets to this point it is asking for your password on the host system.
```
[default] Exporting NFS shared folders...
Preparing to edit /etc/exports. Administrator privileges will be required...
Password:
```

* Once the VM is created, login to the VM via the command
```
vagrant ssh
```


## Issues / Workarounds

* If you see this message:
```
The executable 'ansible-playbook' Vagrant is trying to run was not
found in the PATH variable. This is an error. Please verify
this software is installed and on the path.
```
then you need to install the configuration repo requirements (see the instructions above).  Install the requirements using pip, then re-run the scripts using `vagrant provision`.

* If the `/edx/app/edx/edx-platform` directory in the Vagrant image is empty, it means the provisioning scripts did not complete successfully.  Try re-installing the configuration requirements using pip, then re-run the provisioning scripts using `vagrant provision`.

* If you see this message:
```
    !! ERROR !!

    The last command did not complete successfully,
    For more details or trying running the
    script again with the -v flag.
```
check that you are running Vagrant commands from `configuration/vagrant/release/dosa/devstack` and NOT from the `edx-platform` directory.  There is an older Vagrantfile in `edx-platform` that will eventually be deprecated in favor of devstack.

* **Ubuntu**: if you see this message:
```
* It appears your machine doesn't support NFS, or there is not an
adapter to enable NFS on this machine for Vagrant. Please verify
that `nfsd` is installed on your machine, and try again. If you're
on Windows, NFS isn't supported. If the problem persists, please
contact Vagrant support.
```
you need to install nfs using this command:
```
sudo apt-get install nfs-common nfs-kernel-server
```

* If you get an error such as `NS_ERROR_FAILURE`, try upgrading VirtualBox (4.3.2 seems to solve this on OS/X Mavericks).

* If you are working on an Ubuntu workstation and your home directory is encrypted you will likely run into NFS problems. To work around the issue set `VAGRANT_MOUNT_BASE` to a dir outside the encrypted volume.

* **Mac OS X**: Sometimes, NFS fails the first time you start Vagrant on Mac OS X.  If you see this message: 
```
[default] Mounting NFS shared folders...
The following SSH command responded with a non-zero exit status.
Vagrant assumes that this means the command failed!
mount -o 'vers=3,udp' 192.168.33.1:'/path/to/devstack/edx-platform' /edx/app/edxapp/edx-platform
Stdout from the command:
Stderr from the command:
stdin: is not a tty
mount.nfs: requested NFS version or transport protocol is not supported
```
then reload, restart, and re-provision the instance using these commands:
```
vagrant reload
vagrant up
vagrant provision
```

# Using the edX devstack

## LMS Workflow

* Within the VM instance, switch to the edxapp account:
```
sudo su edxapp
```
*This will source the edxapp environment (`/edx/app/edxapp/edxapp_env`) so that the venv python, rbenv ruby and rake are in your search path.  It will also set the current working directory to the edx-platform repository (`/edx/app/edxapp/edx-platform`).*

* Update Python and Ruby requirements:
```
pip install -r requirements/edx/base.txt 
bundle install
```
*(You need to run this the first time you start the server and when Python or Ruby requirements change.)*

* Compile Sass and CoffeeScript:
```
rake assets[lms,devstack]
```
*(You need to run this the first time you start the server and when Sass or CoffeeScript files change.)*

* Start the server
```
./manage.py lms runserver --settings=devstack 0.0.0.0:8000
```

* Open a browser on your host machine and navigate to ``http://localhost:8000/`` to load the LMS.  (Vagrant will forward port 8000 to the LMS server running in the VM.)

## Studio Workflow

* Within the VM instance, switch to the edxapp account:
```
sudo su edxapp
```
*This will source the edxapp environment (`/edx/app/edxapp/edxapp_env`) so that the venv python, rbenv ruby and rake are in your search path.  It will also set the current working directory to the edx-platform repository (`/edx/app/edxapp/edx-platform`).*

* Update Python and Ruby requirements.
```
pip install -r requirements/edx/base.txt 
bundle install
```
*(You need to run this the first time you start the server and when Python or Ruby requirements change.)*

* Compile Sass and CoffeeScript:
```
rake assets[cms,devstack]
```
*(You need to run this the first time you start the server and when Sass or CoffeeScript files change.)*

* Start the server
```
./manage.py cms runserver --settings=devstack 0.0.0.0:8001
```

* Open a browser on your host machine and navigate to ``http://localhost:8001/`` to load Studio.  (Vagrant will forward port 8001 to the Studio server running in the VM.)

## Forum Workflow

* Within the VM instance, switch to the forum account
```
sudo su forum
```

* Update Ruby requirements
```
bundle install
```

* Start the server
```
ruby app.rb
```

* Access the API at ``localhost:4567`` (Vagrant will forward port 4567 to the Forum server running in the VM.)


## Running LMS/Studio Tests

* Within the VM instance, switch to the ``edxapp`` account
```
sudo su edxapp
```
 
* Run the Python unit tests
```
rake test:python
```

* Run the JavaScript unit tests
```
rake test:js
```

* Run the LMS and Studio acceptance tests
```
rake test:acceptance
```

See [the docs on testing edx-platform](https://github.com/edx/edx-platform/blob/master/docs/internal/testing.md) for detailed information about writing and running tests.

## Updating Application Versions

* In your nfs export directory you can checkout, change branches, etc and the python dev server will automatically restart