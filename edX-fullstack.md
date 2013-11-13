The ***fullstack*** configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)
* Xqueue (queuing server that uses RabbitMQ for custom graders)
* Forums / elasticsearch / ruby (discussion forums)
* Demo course 
* ORA - take a submission, passes it through machine learning grading, peer grading, and staff grading as appropriate
* Discern -  machine-learning-based automated textual classification as an API service
* Ease - a library that allows for machine learning based classification of textual content

# Installing edX using a pre-built Vagrant fullstack image

* Install VirtualBox >= 4.2.12 and Vagrant >= 1.3.1
* Run the following commands:

```
git clone https://github.com/edx/configuration
cd configuration
sudo pip install requirements.txt # or use a python virtualenv
cd vagrant/release/dosa/fullstack
vagrant up --no-provision
```

The first time you create the instance, Vagrant will download the base box, which is about 2GB.
After downloading the base box, Vagrant will automatically provision your new virtual server using the Ansible scripts from this repo.
If you destroy and recreate the VM, Vagrant will re-use the box it downloaded.
