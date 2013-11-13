# LMS Workflow

1. Within the Vagrant instance, switch to the ``edxapp`` account:
```
sudo su edxapp
```
2. Compile Sass and CoffeeScript:

```
rake assets[lms,devstack]
```

3. Update Python requirements:

```
pip install -r requirements/edx/base.txt
```

4. Update the Ruby requirements:

```
bundle install
```

5. Start the LMS using runserver

```
./manage.py lms runserver --settings=devstack 0.0.0.0:8000
```

6. Open a browser on your host machine and navigate to ``localhost:8000`` to load the LMS.  (Vagrant will forward port 8000 to the LMS server running in the VM.)


Studio Workflow
---------------

1. Within the Vagrant instance, switch to the ``edxapp`` account:

```
sudo su edxapp
```

2. Compile Sass and CoffeeScript:
```
rake assets[cms,devstack]
```
3. Update Python requirements:
```
pip install -r requirements/edx/base.txt
```
4. Update the Ruby requirements:

```
bundle install
```

5. Start Studio using runserver

```
./manage.py cms runserver --settings=devstack 0.0.0.0:8001
```

6. Open a browser on your host machine and navigate to ``localhost:8001`` to load Studio.  (Vagrant will forward port 8001 to the Studio server running in the VM.)


Forum Workflow
--------------

1. Within the Vagrant instance, switch to the ``forum`` account:

```
sudo su forum
```

2. Update Ruby requirements:

```
bundle install
```

3. Start the server:

```
ruby app.rb
```

4. Access the API at ``localhost:4567`` (Vagrant will forward port 4567 to the Forum server running in the VM.)


# Running LMS/Studio Tests


1. Within the Vagrant instance, switch to the ``edxapp`` account:

```
sudo su edxapp
```

2. Run the Python unit tests:

```
rake test:python
```

3. Run the JavaScript unit tests:

```
rake test:js
```

4. Run the LMS and Studio acceptance tests:

```
 rake test:acceptance
```

See `edx-platform testing documentation`__ for detailed information about writing and running tests.
https://github.com/edx/edx-platform/blob/master/docs/internal/testing.md


# Updating the Environment

If system requirements change, you will need to update the Vagrant instance:

1. Checkout the release branch of the configuration repo:

```
git checkout release
git pull
```

2. From the ``configuration/vagrant/devstack`` directory, provision the Vagrant instance:

```
vagrant provision
```

This process will perform a ``git clean`` of the ``edx-platform`` and ``cs_comments_service`` repositories, so make sure that any changes you had are checked in or stashed.


# Recreating the Environment

To destroy and recreate the environment:

```
vagrant destroy
vagrant up
```

This will perform a ``git clean`` of the ``edx-platform`` and ``cs_comments_service`` repositories.  You will also lose any work stored in the Vagrant instance as that instance will be destroyed and a new one created from scratch.
