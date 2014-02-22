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

There are two documented ways to install the edX Production Stack:
* [using Vagrant and Virtualbox](https://github.com/edx/configuration/wiki/Installation-instructions-for-edx-Production-stack--using-Vagrant-image-and-Virtualbox)
* [from scratch on a single Ubuntu 12.04 server](https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-Installation)

*Either way, see [edX-Managing-the-Production-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Production-Stack) for how to manage and update the server once it is running*