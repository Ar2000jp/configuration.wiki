Configuring Edx
===============

This repo holds the scripts used to set up and operate the edX
platform.  There are three levels :

* **CloudFormation** -- provision and set up the set of services you
  need to host the edX stack with Amazon Web Services.  A lot of the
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

  [1]: https://github.com/edx/configuration/blob/master/README.md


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


Ansible Conventions
==================

* group_vars/all - Contains variable definitions that apply to all roles.
* "common" role - Contains variables and tasks that apply to all roles.
* Variable overrides - Some variables are only used as command-line overrides using the "-e" option, for these the convention is to prefix them with `c_`
* Roles variables - Variables specific to a role should be defined in <role>/vars/main.yml. All variables should be prefixed with the role name.
* Role defaults - Default variables should configure a role to install edx in such away that all services can run on a single server
* Role names - Terse, one word, no underscores and start with a lowercase letter.
* Role task names - Terse, descriptive, spaces are OK and should be prefixed with the role name.
* Role handlers - Terse, descriptive, spaces are OK and should be prefixed with the role name
* Module arguments - avoid lines longer than 100chars

```
- name edxapp create database
  mysql_db: db=edxapp state=present encoding=utf8
```

```
- name edxapp create database
  mysql_db: >
    db=edxapp 
    state=present 
    encoding=utf8
```
```
- name edxapp create database
  module: mysql_db:
  db: edxapp 
  state: present 
  encoding: utf8
```

* Variables and quoting - Use Jinja style variable names and quote them, example:
```
  mysql_db: >
    db="{{ db_name }}"
    state=present 
    encoding=utf8
```

* Tests - For automated integration tests every role should contain a test.yml file that is included and run when a `run_tests` var is set to validate the role installation on a single instance.
* Deploys - Every role should have a deploy.yml with a list of tasks that start with service stop and end with a service start that is run to deploy an application update. 
* Deploy handers - Every role should have one or more handler for restarting the service(s), for tasks that run in main.yml that require service restarts they/it will be notified.
* Tags - Every task in `deploy.yml` should be tagged with `deploy`

