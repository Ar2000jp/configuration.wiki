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

#### Prepare the ubuntu precise box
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
git checkout named-release/birch/rc
pip install -r requirements.txt
```
Edit the filed named `inventory.ini` and replace the ip address with the ip address of your precise box and run this command.
```
ansible-playbook ./vagrant-fullstack.yml \
-i inventory.ini -u root \
--private-key ~/.ssh/id_rsa \
-e edx_platform_version=named-release/birch/rc \
-e ora2_version=named-release/birch/rc \
-e certs_version=named-release/birch/rc \
-e forum_version=named-release/birch/rc \
-e xqueue_version=named-release/birch/rc
```
## Large Installations

## edX.org Deployment