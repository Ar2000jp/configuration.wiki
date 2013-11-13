# LMS Workflow

```
sudo su edxapp
rake assets[lms,devstack]
pip install -r requirements/edx/base.txt
bundle install
./manage.py lms runserver --settings=devstack 0.0.0.0:8000

```

* Within the Vagrant instance, switch to the edxapp account
* Compile Sass and CoffeeScript 
* Update Python requirements 
* Update the Ruby requirements
* Start the LMS using runserver
* Open a browser on your host machine and navigate to ``localhost:8000`` to load the LMS.  (Vagrant will forward port 8000 to the LMS server running in the VM.)


# Studio Workflow

```
sudo su edxapp
rake assets[cms,devstack]
pip install -r requirements/edx/base.txt
bundle install
./manage.py cms runserver --settings=devstack 0.0.0.0:8001
```
* Within the Vagrant instance, switch to the edxapp account 
* Compile Sass and CoffeeScript
* Update Python requirements
* Update the Ruby requirements 
* Start Studio using runserver 
* Open a browser on your host machine and navigate to ``localhost:8001`` to load Studio.  (Vagrant will forward port 8001 to the Studio server running in the VM.)


# Forum Workflow

```
sudo su forum
bundle install
ruby app.rb
```

* Within the Vagrant instance, switch to the forum account
* Update Ruby requirements 
* Start the server 
* Access the API at ``localhost:4567`` (Vagrant will forward port 4567 to the Forum server running in the VM.)


# Running LMS/Studio Tests

* Within the Vagrant instance, switch to the ``edxapp`` account - `sudo su edxapp`
* Run the Python unit tests - `rake test:python`
* Run the JavaScript unit tests - `rake test:js`
* Run the LMS and Studio acceptance tests - `rake test:acceptance`
See [the docs on testing edx-platform](https://github.com/edx/edx-platform/blob/master/docs/internal/testing.md) for detailed information about writing and running tests.

# Updating Application Versions


* In your nfs export directory you can checkout, change branches, etc andpython dev server will automatically restart
* See instructions on [how to deploy updates](https://github.com/edx/configuration/wiki/Updating-configuration-versions-on-a-single-server-or-vagrant) if you would like to exercise the full pipeline


# Recreating the Environment
```
vagrant destroy
vagrant up
```
* To destroy and recreate the environment:
