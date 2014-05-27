TASK: [mongo | install mongo server and recommends] ***************************
failed: [localhost] => {"failed": true, "item": ""}
stderr: E: There are problems and -y was used without --force-yes

stdout: Reading package lists...
Building dependency tree...
Reading state information...
The following packages will be DOWNGRADED:
  mongodb-10gen
0 upgraded, 0 newly installed, 1 downgraded, 0 to remove and 3 not upgraded.
Need to get 0 B/87.9 MB of archives.
After this operation, 420 kB disk space will be freed.

msg: 'apt-get install 'mongodb-10gen=2.4.7' ' failed: E: There are problems and -y was used without --force-yes


FATAL: all hosts have already failed -- aborting

PLAY RECAP ********************************************************************
           to retry, use: --limit @/root/edx_sandbox.retry

localhost                  : ok=50   changed=3    unreachable=0    failed=1
