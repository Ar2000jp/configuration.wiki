= How Do I install a specific version of edx =

You can specify the versions in the roles. For the edx-plaform it is the variable 'edx_platform_commit', which is by default set to 'release'. The variable can be anything which git recognizes in a checkout (e.g. hotfix-2013-09-06, HEAD, master, <somecrazySHA>, etc.)

= I got an error, rbenv cannot make temporary directory =

This is probably due to a ansible version >= 1.3. Try version 1.2.3.