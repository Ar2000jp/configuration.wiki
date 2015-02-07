Placeholder for details around installation alternatives and best-practices.

## Small Single Server Installation:

Assumptions:
* You are using a mac
* You know git, brew, pip, virtualenv and have it working
* You have activated a virtualenv and are working inside that env
* You have an ubuntu precise box running somewhere on the public internet
* You have superuser access to that box 
* You have your private key stored in ~/.ssh/id_rsa  
```
git clone https://github.com/edx/configuration.git
cd configuration
git checkout named-release/birch/rc
```
Edit the filed named `inventory.ini` and replace the ip address with the ip address of your precise box and run this command.
```
ansible-playbook ./vagrant-fullstack.yml \
-i inventory.ini -u root \
--private-key ~/.ssh/ec2-oregon.pem \
-e edx_platform_version=named-release/birch/rc \
-e ora2_version=named-release/birch/rc \
-e certs_version=named-release/birch/rc \
-e forum_version=named-release/birch/rc \
-e xqueue_version=named-release/birch/rc
```
## Large Installations

## edX.org Deployment