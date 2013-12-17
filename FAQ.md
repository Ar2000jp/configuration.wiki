# Is edx production ready?

"Yes and no".
Yes, edx is used productively on edx.org and productively.
No, not necessarily. The installation procedure of edx is done by the edx/configuration repo, which itself is claiming to be in alpha stage. Your sysadmin may not consider it "setup.exe and ok" ;)

# How Do I install a specific version of edx

You can specify the versions in the roles. For the edx-plaform it is the variable 'edx_platform_version', which is by default set to 'release'. The variable can be anything which git recognizes in a checkout (e.g. hotfix-2013-09-06, HEAD, master, <somecrazySHA>, etc.)

A list of releases is available at https://github.com/edx/configuration/releases

However, if you use the branch called 'release' for edx-platform *and* configuration, you should be fine.

Older Versions of configuration use the variable edx_platform_commit instead of edx_platform_version.

# Email doesnt work

After the playbook runs through on your ubuntu 12.04 machine, you should dpkg reconfigure postfix to accomodate your IT infrastructure

If you're running in a virtualbox just to kick the tires, you could do the following
 * show your mail queue of unsent mail with `mailq`
 * as root or sudo, get the content of the mail with `postcat -q <queue name>`


# Where are the log files ?
* nginx: /mnt/logs/nginx
* elasticsearch:
* cms: /mnt/logs/cms/
* lms: /mnt/logs/lms/
* mongodb: /edx/var/log/mongo/mongodb.log

# When registering a new account, I get a server error
You are probably using a playbook which got the "direct" entry removed in the 'MODULESTORE' for the cms.auth. Use a different playbook.
Are you cloning the release version of the configuration repo?

# My playbook breaks at point XXX

## rbenv, cannot make temporary directory
This is probably due to a ansible version >= 1.3. Try version 1.2.3.

## listening on port 4567
This is an open issue.

##