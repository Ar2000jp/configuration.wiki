# CAUTION: WORK IN PROGRESS

Placeholder for details around installation alternatives and best-practices.

## Small Single Server Installation:

#### Assumptions:
* You are using a mac
* You know git, brew, pip, virtualenv and have it working
* You have activated a NEW virtualenv and are working inside that NEW env
* You have an ubuntu precise box running somewhere on the public internet
* You have `root` access to that box 
* You have your private key `~/.ssh/id_rsa` stored safely in your mac 

#### Prepare the ubuntu precise box - has at least 4GB RAM
```
sudo apt-get update -y
sudo apt-get upgrade -y
sudo reboot
sudo apt-get install -y build-essential software-properties-common python-software-properties curl git-core libxml2-dev libxslt1-dev libfreetype6-dev python-pip python-apt python-dev
sudo pip install --upgrade pip
sudo pip install --upgrade virtualenv
```
#### On your mac
```
git clone https://github.com/edx/configuration.git
cd configuration
git checkout named-release/birch.rc3
pip install -r requirements.txt
cd playbooks
```
Edit the filed named `inventory.ini` and replace the ip address with the ip address of your precise box and run this command.
```
ansible-playbook ./vagrant-fullstack.yml \
-i inventory.ini -u root \
--private-key ~/.ssh/id_rsa \
-e edx_platform_version=named-release/birch.rc3 \
-e ora2_version=named-release/birch.rc3 \
-e certs_version=named-release/birch.rc3 \
-e forum_version=named-release/birch.rc3 \
-e xqueue_version=named-release/birch.rc3 \
-e configuration_version=named-release/birch.rc3
```
## Large Installations

## edX.org Deployment

EdX.org is deployed via Amazon's cloudformation service to Amazon EC2.  You can see the cloudformation template at https://github.com/edx/configuration/blob/master/cloudformation_templates/edx-reference-architecture.json.  

As of 2015-02-18, the deployment looks like this:

#### EdXApp Servers (10 c3.4xlarge instances)
  - [edxapp.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/edxapp.yml)
  - 1 external ELB hosting courses.edx.org

#### Forum Servers (2 m1.large instances)
  - [forum.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/forum.yml)
  - 1 internal ELB hosting prod-edx-forum.edx.org

#### CommonCluster Servers (3 m3.large instances)
  - [commoncluster.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/commoncluster.yml)
  - 4 internal ELBs hosting 
     - ElasticSearch
     - RabbitMQ
     - XQueue
     - XQueue internal

#### Worker Servers (2 m2.4xlarge instances)
  - [edxapp.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/edxapp.yml)

#### xqwatcher Servers (2 m3.medium instances)
  - [xqwatcher.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/xqwatcher.yml)

#### Insights Servers (2 m3.medium instances)
  - [insights.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/insights.yml)
  - 1 ELB hosting insights.edx.org

#### Certificates Servers (1 m3.medium instance)
  - [certs.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/certs.yml)

#### MongoDB Hosted via Compose.io
  - Can also be deployed using [mongo.yml](https://github.com/edx/configuration/blob/master/playbooks/edx-east/mongo.yml)

#### MySQL Hosted via AWS RDS (Multi-AZ deployment of size db.m2.4xlarge)
  - Can also be deployed using a cluster of any mysql compatible database server.

#### Misc
  - Various legacy graders
  - Analytics related servers
  - Admin & Monitoring servers