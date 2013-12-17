# Summary

Using special deploy plays you can update the application version of your running server with ansible.

## Setup

* Clone the configuration repo and install ansible (Skip this step if you have done this already)
```bash
git clone -b release https://github.com/edx/configuration
cd configuration
sudo pip install -r requirements.txt
```


* Confirm that you can ssh using key authentication, use the vagrant user for vagrant provisioned VMsVMs
```bash
ssh-add ~/.vagrant.d/insecure_private_key 
ssh vagrant@192.168.33.10
```
**Deploys will not work if you are unable to ssh directly into your box with full sudo access without provising a password**



## Update edx-platform

*These instructions assume that the username is vagrant and the IP address is 192.168.33.10, for other servers substitute these with the IP of the box you are deploying and a user with passwordless login and full sudo access*

```bash
cd playbooks/edx-east
ansible-playbook deploy_edxapp.yml  -i "192.168.33.10,"  --user vagrant --tags deploy \
-e 'edx_platform_version=master'
```
**If you are using an older version of the configuration repo, you need to use 'edx_platform_commit' instead of 'edx_platform_version'**
## Update forums

```bash
cd playbooks/edx-east
ansible-playbook deploy_edxapp.yml  -i "192.168.33.10,"  --user vagrant --tags deploy \
-e 'forum_version=master'
```


