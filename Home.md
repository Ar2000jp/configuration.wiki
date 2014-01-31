# About

This repo holds the scripts used to set up and operate the edX
platform.

* **Ansible** -- takes raw compute resources and configures them so they
   can run edX services.  
* **CloudFormation** -- provision and set up the set of services you
  need to host the edX stack with Amazon Web Services.  A lot of the
  Amazon alphabet soup is brought to the party:
    * Servers (EC2)
    * Network access control, NAT, and policy (VPC)
    * Primary Student Database in MySQL (RDS)
    * Load Balancers (ELB)
    * Memcache (ElastiCache)

Please see our Ansible [coding conventions](https://github.com/edx/configuration/wiki/Ansible-Coding-Conventions) before contributing to this repo.

## Where to get more info

* The Mailing list 'edx-code' on googlegroups.
* The IRC is '#edx-code' on freenode.
* For FAQ's, see:
  * devstack [Issues & Workarounds](wiki/edX-Developer-Stack#issues--workarounds) section;
  * [edX-Managing-the-Production-Stack](wiki/edX-Managing-the-Production-Stack);
  * general information and FAQ's on the [edx-platform wiki](https://github.com/edx/edx-platform/wiki).

# Installation 

* [edX Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) - for development, not production
* [edX Production Stack](https://github.com/edx/configuration/wiki/edX-Production-Stack) - this is all edX services 
running on a single server in a production like configuration
* [edX AMIs](https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-Installation#wiki-running-the-openedx-platform-on-a-single-server-in-aws) - launch edX in AWS on a single server using a pre-installed image
* [edX Ubuntu 12.04 installation](https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-Installation#wiki-installing-edx-on-a-single-ubuntu-1204-precise-server-from-scratch) - this will install edX on an existing Ubuntu 12.04 server

*For the production stack configurations see [edX-Managing-the-Production-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Production-Stack) for how to manage and update the server once it is running*


# Other links
* [Stanford notes](https://github.com/edx/configuration/wiki/Stanford-Notes)
* [AWS Installation Notes](https://github.com/edx/configuration/wiki/AWS-Installation)