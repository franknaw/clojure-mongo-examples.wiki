## Setup centralized logging management server
* Install if needed: `yum install rsyslog`
* Edit `/etc/rsyslog.conf`
* Enable syslog server to listen on TCP
  * Nncomment `$ModLoad imtcp`
  * Uncomment `$InputTCPServerRun 514`  
* Enable syslog server to listen on UDP
  * Nncomment `$ModLoad imudp`
  * Uncomment `$InputUDPServerRun 514`  
* Start syslog server
  * `systemctl start rsyslog`
  * `service rsyslog start`
* Verify service is running: `netstat -antup | grep 514`
* Enable services to write to syslog
  * `*.info;mail.none;authpriv.none;cron.none @192.168.0.10:514`
* Open firewall port
  * `firewall-cmd --permanent --add-port=514/tcp && firewall-cmd --reload`
  * `-A INPUT -m state --state NEW -m tcp -p tcp -s 192.168.12.0/24 --dport 514 -j ACCEPT`
  * `-A INPUT -m state --state NEW -m ucp -p udp -s 192.168.12.0/24 --dport 514 -j ACCEPT`
* View logs, should see the various client logs
  * `tail -f /var/log/messages`


### Tomcat (version 8) logs to syslog
* Configure Tomcat to use Log4j rather than java.util.logging for all Tomcat's internal logging.
* Download Log4j jars (log4j, tomcat-juli.jar, tomcat-juli-adapters.jar - requires v1.2.x) and copy to $CATALINA_HOME/lib
* Replace $CATALINA_HOME/bin/tomcat-juli.jar with tomcat-juli.jar from "extras".
* Delete $CATALINA_BASE/conf/logging.properties to prevent java.util.logging generating zero length log files.
* Create a log4j.properties files with the desired appenders.
* og4j.rootLogger=INFO, CATALINA, SYSLOG
* Note: Created a java maven project to download the Juli jars specific to the tomcat version.

### Define Appenders
`log4j.appender.CATALINA=org.apache.log4j.DailyRollingFileAppender`
`log4j.appender.CATALINA.File=${catalina.base}/logs/catalina.log`
`log4j.appender.CATALINA.Append=true`
`log4j.appender.CATALINA.Encoding=UTF-8`
##### Roll-over the log once per day
`log4j.appender.CATALINA.DatePattern='.'yyyy-MM-dd'.log'`
`log4j.appender.CATALINA.layout = org.apache.log4j.PatternLayout`
`log4j.appender.CATALINA.layout.ConversionPattern = %d [%t] %-5p %c- %m%n`

`log4j.appender.LOCALHOST=org.apache.log4j.DailyRollingFileAppender`
`log4j.appender.LOCALHOST.File=${catalina.base}/logs/localhost.log`
`log4j.appender.LOCALHOST.Append=true`
`log4j.appender.LOCALHOST.Encoding=UTF-8`
`log4j.appender.LOCALHOST.DatePattern='.'yyyy-MM-dd'.log'`
`log4j.appender.LOCALHOST.layout = org.apache.log4j.PatternLayout`
`log4j.appender.LOCALHOST.layout.ConversionPattern = %d [%t] %-5p %c- %m%n`

`log4j.appender.MANAGER=org.apache.log4j.DailyRollingFileAppender`
`log4j.appender.MANAGER.File=${catalina.base}/logs/manager.log`
`log4j.appender.MANAGER.Append=true`
`log4j.appender.MANAGER.Encoding=UTF-8`
`log4j.appender.MANAGER.DatePattern='.'yyyy-MM-dd'.log'`
`log4j.appender.MANAGER.layout = org.apache.log4j.PatternLayout`
`log4j.appender.MANAGER.layout.ConversionPattern = %d [%t] %-5p %c- %m%n`

`log4j.appender.HOST-MANAGER=org.apache.log4j.DailyRollingFileAppender`
`log4j.appender.HOST-MANAGER.File=${catalina.base}/logs/host-manager.log`
`log4j.appender.HOST-MANAGER.Append=true`
`log4j.appender.HOST-MANAGER.Encoding=UTF-8`
`log4j.appender.HOST-MANAGER.DatePattern='.'yyyy-MM-dd'.log'`
`log4j.appender.HOST-MANAGER.layout = org.apache.log4j.PatternLayout`
`log4j.appender.HOST-MANAGER.layout.ConversionPattern = %d [%t] %-5p %c- %m%n`

`log4j.appender.CONSOLE=org.apache.log4j.ConsoleAppender`
`log4j.appender.CONSOLE.Encoding=UTF-8`
`log4j.appender.CONSOLE.layout = org.apache.log4j.PatternLayout`
`log4j.appender.CONSOLE.layout.ConversionPattern = %d [%t] %-5p %c- %m%n`

`log4j.appender.SYSLOG = org.apache.log4j.net.SyslogAppender`
`log4j.appender.SYSLOG.syslogHost = 127.0.0.1`
`log4j.appender.SYSLOG.layout = org.apache.log4j.PatternLayout`
`log4j.appender.SYSLOG.layout.ConversionPattern = %d [%t] %-5p %c- %m%n`
`log4j.appender.SYSLOG.Facility = LOCAL0`

##### Configure which loggers log to which appenders
`log4j.logger.org.apache.catalina.core.ContainerBase.[Catalina].[localhost]=INFO, LOCALHOST, SYSLOG`
`log4j.logger.org.apache.catalina.core.ContainerBase.[Catalina].[localhost].[/manager]=\
  INFO, MANAGER, SYSLOG`
`log4j.logger.org.apache.catalina.core.ContainerBase.[Catalina].[localhost].[/host-manager]=\
  INFO, HOST-MANAGER, SYSLOG`

### MongoDB logs to syslog
#### Enable config file via mongo startup
* Edit startup script /etc/init.d/mongod
* Add `CONFIGFILE="/etc/mongod.conf"` and `OPTIONS=" -f $CONFIGFILE"`

#### Edit mongo config file `/etc/mongod.cong` to specify `syslog` as the system log destination.
* Under section `systemLog:`
* Change destination to `destination: syslog`
* Add log facility property `syslogFacility: local3`
* Comment out `logAppend:` and `path:`
* Setup local RSyslog service with forwarding to RSyslog server on AV3Con.

### MongoDB logs to syslog - BETTER WAY.
For production instances the preferred approach is to have mongo write to file and then have rsyslog read from mongo file. 
* Enable mongo to read from config file in mongo init script - see above.
* Add mongo rsyslog config file to /etc/rsyslog.d/mongod.conf
```
# RSyslog Configuration for MongoDB /etc/rsyslog.d/mongod.conf
$ModLoad imfile
$InputFileName /var/log/mongodb/mongod.log
$InputFileTag mongodb
$InputFileStateFile mongodb-state
$InputFileFacility local3
$InputRunFileMonitor
local3.* action(type="omfwd" target="localhost" port="514" protocol="udp" action.resumeRetryCount="100" queue.type="linkedList" queue.size="10000")
```
* Edit /etc/Mongod.conf and configure to write log file.
```
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log
```


### Reference links
* https://www.itzgeek.com/how-tos/linux/centos-how-tos/setup-syslog-server-on-centos-7-rhel-7.html
* http://tomcat.apache.org/tomcat-8.0-doc/logging.html#Using_Log4j
* https://mvnrepository.com/artifact/org.apache.tomcat.extras
* http://logging.apache.org/log4j/1.2/download.html
* https://www.badllama.com/content/tomcat-7-logging-syslog-log4j
* https://docs.mongodb.com/manual/reference/configuration-options/
* https://docs.mongodb.com/manual/reference/log-messages/
* https://platformengineer.com/forward-mongodb-log-to-remote-syslog-server/
