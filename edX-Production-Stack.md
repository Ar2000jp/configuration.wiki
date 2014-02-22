The ***fullstack*** configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)
* Xqueue (queuing server that uses RabbitMQ for custom graders)
* Forums / elasticsearch / ruby (discussion forums)
* Demo course 
* ORA - take a submission, passes it through machine learning grading, peer grading, and staff grading as appropriate
* Discern -  machine-learning-based automated textual classification as an API service
* Ease - a library that allows for machine learning based classification of textual content

*For a comparison, look at the [Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) page*

There are three documented ways to install the edX Production Stack:
* [using Vagrant and Virtualbox](https://github.com/edx/configuration/wiki/edx-Production-stack--installation-using-Vagrant-Virtualbox)
* [from scratch on a single Ubuntu 12.04 server](https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-Installation)
* [using an Amazon Web Services pre-installed image, on a single server](https://github.com/edx/configuration/wiki/Single-AWS-server-installation-using-Amazon-Machine-Image)

*Once the production stack is installed, see [edX-Managing-the-Production-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Production-Stack) for how to manage and update the server once it is running*