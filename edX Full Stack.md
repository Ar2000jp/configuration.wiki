The edX fullstack is a production-like installation of edX, including a number of the services that make up edX as we run it.  We do not recommend using fullstack for your production installation of edX. **(this comment needs updating)**

The ***fullstack*** configuration has the following components:
* LMS (student facing website)
* Studio (course authoring)
* Xqueue (queuing server that uses RabbitMQ for custom graders)
* Forums / elasticsearch / ruby (discussion forums)
* Demo course 

*For a comparison, look at the [Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) page*

There are three documented ways to install the edX Full Stack:
* [using Vagrant and Virtualbox](https://github.com/edx/configuration/wiki/edx-Full-stack--installation-using-Vagrant-Virtualbox)
* [from scratch on a single Ubuntu 12.04 server](https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-64-bit-Installation)
* [using an Amazon Web Services pre-installed image, on a single server](https://github.com/edx/configuration/wiki/Single-AWS-server-installation-using-Amazon-Machine-Image)

*Once the production (full) stack is installed, see [edX-Managing-the-Full-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Full-Stack) for how to manage and update the server*