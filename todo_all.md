## ToDo

### Bugfix

* Need fix the problem that caused syslogd and logread to stop working on hi3516ev300 profile

-----

### Improvement

* Integrate the new version of [libjson](https://github.com/json-c/json-c/tree/json-c-0.15) according to the OpenIPC standard and remove the old symlinks
* Create an Initramfs and cpio build for all platforms

-----

### Feature

* Add the launch of the Crond daemon
* Add the Telegram bot script from the old OpenIPC project

-----

### Documentation

* Create a Wiki page for entering data of boards with motors and protocol specifics

-----

### Platform

* Integrate Hi3516Cv500
* Integrate Hi3516Dv100/Hi3516Av100
* Integrate Hi3516Dv300

-----

### Monitoring

* Install a local prometheus server
* Achieve stable telemetric responses
