The ***fullstack*** configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)
* Xqueue (queuing server that uses RabbitMQ for custom graders)
* Forums / elasticsearch / ruby (discussion forums)
* Demo course 
* ORA - take a submission, passes it through machine learning grading, peer grading, and staff grading as appropriate
* Discern -  machine-learning-based automated textual classification as an API service
* Ease - a library that allows for machine learning based classification of textual content

# Installation instructions

* Install VirtualBox >= 4.2.12 and Vagrant >= 1.3.1
* If you haven't already, create a python [virtualenv](http://www.virtualenv.org) for your development and production stacks.
  * If you are running on a deployed server, use `sudo pip...` instead of running `pip` in a virtualenv, but in a locally hosted situation using [virtualenv](http://www.virtualenv.org) is recommended;
* Activate your virtual environment, if you haven't already.
* Run the following commands:

```
git clone https://github.com/edx/configuration
cd configuration
pip install -r requirements.txt  # or sudo pip... if on a deployed server
cd vagrant/release/dosa/fullstack
vagrant up --no-provision
```

The first time you create the instance, Vagrant will download the base box, which is about 2GB.
After downloading the base box, Vagrant will automatically provision your new virtual server using the Ansible scripts from this repo.
If you destroy and recreate the VM, Vagrant will re-use the box it downloaded.