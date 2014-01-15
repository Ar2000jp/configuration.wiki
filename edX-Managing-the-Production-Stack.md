**NOTE**: This is only for the production stack configuration, not for devstack.

= Troubleshooting =

= Managing the server =

== See what services are running ==

`sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf`

you should see something like the following:
```
certs                            RUNNING    pid 19862, uptime 0:00:04
discern                          RUNNING    pid 19926, uptime 0:00:02
discern_celery                   RUNNING    pid 19857, uptime 0:00:04
edxapp:cms                       RUNNING    pid 19884, uptime 0:00:03
edxapp:lms                       RUNNING    pid 19879, uptime 0:00:03
edxapp_worker:cms_default_4      RUNNING    pid 19915, uptime 0:00:03
edxapp_worker:cms_high_1         RUNNING    pid 19901, uptime 0:00:03
edxapp_worker:cms_low_3          RUNNING    pid 19890, uptime 0:00:03
edxapp_worker:lms_default_3      RUNNING    pid 19897, uptime 0:00:03
edxapp_worker:lms_high_4         RUNNING    pid 19922, uptime 0:00:03
edxapp_worker:lms_high_mem_2     RUNNING    pid 19894, uptime 0:00:03
edxapp_worker:lms_low_1          RUNNING    pid 19908, uptime 0:00:03
forum                            RUNNING    pid 19855, uptime 0:00:04
ora                              RUNNING    pid 19875, uptime 0:00:04
ora_celery                       RUNNING    pid 19866, uptime 0:00:04
xqueue                           RUNNING    pid 19853, uptime 0:00:04
xqueue_consumer                  RUNNING    pid 19860, uptime 0:00:04
xserver                          RUNNING    pid 19854, uptime 0:00:04
```

== restarting the LMS and CMS ==

`sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf restart edxapp:

== restarting the workers ==

`sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf restart edxapp_worker:

== Updating Versions using edX repos ==

Use the `/edx/bin/update` to update repo versions on the server.
Examples:
* `sudo /edx/bin/update edx-platform master` - change edx-platform to use the latest on the master branch
* `sudo /edx/bin/update cs_comments_service master` - change the forums service to use the latest on the master branch

== Use a fork of edx-platform in place of the existing edx-platform repo ==

* `sudo rm -rf /edx/edxapp/edx-platform` - change the remote you need to remove the existing edx-platform checkout
* Add the following line to `/edx/etc/server-vars.yml` - `edx_platform_repo: "https://github.com/<user>/edx-platform.git"`
* `sudo /edx/bin/update edx-platform master` - update edx-platform using the forked repo




= Common commands = 
