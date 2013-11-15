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
* Demo course 

# Installing the edX Developer Stack

* Install VirtualBox >= 4.2.12 and Vagrant >= 1.3.4
* Install the ``vagrant-hostsupdater`` plugin:
```
    vagrant plugin install vagrant-hostsupdater
```
* Run the following commands
```
# if you haven't already:
git clone https://github.com/edx/edx-platform
git clone https://github.com/edx/cs_comments_service
# for mounting repositories to the VM:
export VAGRANT_MOUNT_BASE=$PWD
git clone https://github.com/edx/configuration
cd configuration
sudo pip install -r requirements.txt # or use a python virtualenv
cd vagrant/release/dosa/devstack
vagrant up --no-provision
```


The first time you create the instance, Vagrant will download the base box, which is about 2GB.
After downloading the base box, Vagrant will automatically provision your new virtual server using the Ansible scripts from this repo.
If you destroy and recreate the VM, Vagrant will re-use the box it downloaded.

If you get an error such as `NS_ERROR_FAILURE`, try upgrading VirtualBox (4.3.2 seems to solve this on OS/X Mavericks).


# Using the edX devstack

## LMS Workflow - starting the server

```
sudo su edxapp
./manage.py lms runserver --settings=devstack 0.0.0.0:8000

```

* Within the Vagrant instance, switch to the edxapp account
* Start the LMS using runserver
* Open a browser on your host machine and navigate to ``localhost:8000`` to load the LMS.  (Vagrant will forward port 8000 to the LMS server running in the VM.)

## LMS Workflow - optional commands

```
sudo su edxapp
rake assets[lms,devstack] 
pip install -r requirements/edx/base.txt 
bundle install
```

* Within the Vagrant instance, switch to the edxapp account
* Compile Sass and CoffeeScript 
* Update Python requirements 
* Update the Ruby requirements

## Studio Workflow, starting the server

```
sudo su edxapp
./manage.py cms runserver --settings=devstack 0.0.0.0:8001
```

* Within the Vagrant instance, switch to the edxapp account 
* Start Studio using runserver 
* Open a browser on your host machine and navigate to ``localhost:8001`` to load Studio.  (Vagrant will forward port 8001 to the Studio server running in the VM.)

## Studio workflow - optional commands

```
sudo su edxapp
rake assets[cms,devstack]
pip install -r requirements/edx/base.txt
bundle install
```

* Within the Vagrant instance, switch to the edxapp account 
* Compile Sass and CoffeeScript
* Update Python requirements
* Update the Ruby requirements 

## Forum Workflow

```
sudo su forum
bundle install
ruby app.rb
```

* Within the Vagrant instance, switch to the forum account
* Update Ruby requirements 
* Start the server 
* Access the API at ``localhost:4567`` (Vagrant will forward port 4567 to the Forum server running in the VM.)


## Running LMS/Studio Tests

```
sudo su edxapp
rake test:python
rake test:js
rake test:acceptance
```

* Within the Vagrant instance, switch to the ``edxapp`` account 
* Run the Python unit tests
* Run the JavaScript unit tests
* Run the LMS and Studio acceptance tests 
See [the docs on testing edx-platform](https://github.com/edx/edx-platform/blob/master/docs/internal/testing.md) for detailed information about writing and running tests.

## Updating Application Versions


* In your nfs export directory you can checkout, change branches, etc and the python dev server will automatically restart
* See instructions on [how to deploy updates](https://github.com/edx/configuration/wiki/Updating-configuration-versions-on-a-single-server-or-vagrant) if you would like to exercise the full pipeline


## Recreating the Environment
```
vagrant destroy
vagrant up
```
* To destroy and recreate the environment: