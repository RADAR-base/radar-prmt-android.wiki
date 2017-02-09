The [UDOO standard image](Android Installation) comes with ntpd installed. To keep the time of the UDOO current, add the following to the end of `/init.rc`:
```shell
su
echo "service ntpd /system/xbin/ntpd -n -p 0.pool.ntp.org -p 1.pool.ntp.org -p 2.pool.ntp.org -p 3.pool.ntp.org" >> /init.rc
```
Then run the commands in the first answer of a [StackOverflow question](http://stackoverflow.com/questions/9768103/make-persistent-changes-to-init-rc) to persist this change in the configuration.

If other NTP servers will be used, remove the entries `-p X.pool.ntp.org` in the command above and add `-p [LOCAL_NTP_SERVER]` where LOCAL_NTP_SERVER is the address of your local NTP server.