* Each container has STDIN, STDOUT and STDERR streams associated
* When we run a container using `-i` option, then keyboard is attached to container STDIN
* `docker logs <container_ID>` command is used to get STDOUT and STDERR stream associated with the container
* Docker support multiple logging drivers. Docker logging driver can be changed easily
* If no logging driver is specified at the time of running driver, the default set at Docker level is used
* Logging driver can be changed at the time of running the container using `--log-driver` option
* Couple of logging driver options available - 
   * json-file
   * none
   * syslog
   * local
   * journalid
   * splunk
   * awslogs
* The docker logs command is not available for drivers other than json-file and joirnalid