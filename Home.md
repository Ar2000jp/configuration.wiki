Configuring Edx
===============

This repo holds the scripts used to set up and operate the edX
platform.  There are three levels

* **CloudFormation** -- provision and set up the set of services you
  need to host the edX stack with Amazon Web Serivces.  A lot of the
  Amazon alphabet soup is brought to the party:
    * Servers (EC2)
    * Network access control, NAT, and policy (VPC)
    * Primary Student Database in MySQL (RDS)
    * Load Balancers (ELB)
    * Memcache (ElastiCache)

* **Ansible** -- takes raw compute resources and configures them so they
   can run edX services.  

* **Fabric** -- release software to your cluster.  There is thought that
  someday it might make sense to recode this in ansible, to reduce the
  number of tools and overall complexity, but that's not underway as of
  June 2013.
 
The project [README file][1] has most of the design and other technical
descriptions of how this should work.  This page is for storing
operational notes on running the platform.  In addition to just be
useful for the team, the hope is these will be useful examples for
others how we actually do our jobs.

  [1]: https://github.com/edx/configuration/blob/master/README.mdp


## Stanford Notes ##

These are some of the steps and commands that we use to operate our 
instance of edX here at Stanford. 

### Updating Configurations

```
cd playbook
ansible-playbook -vvv -i ./ec2.py -c ssh edxapp_prod.yml --tags=lms-env,cms-env,lms-preview-env
```

### Restarts

```
cd configuration
fab -u ubuntu tags:environment=prod,function=webserver -- 'sudo stop edxapp && sudo start edxapp'
```

### Install

```
cd configuration
fab -u ubuntu tags:environment=prod,function=webserver cache.from_strings:edx-platform=81c567723088ac1d5a409ee942dae8ee3b69380e git.deploy
```





