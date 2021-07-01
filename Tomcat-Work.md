
## A2T Access Log Valve
The A2T access log valve is a component that extends the Tomcat Valve API and is inserted into the request processing pipeline for the A2T Catalina container.  The component writes HTTP access logs to the A2T MongoDB instance, this then allows access to real-time user request information. (user metrics).  The following outlines the procedures for configuring and deploying.

1. Add the following to the Tomcat server.xml file (near the bottom of the file)
> 
       <Valve className="a2t.tomcat.valve.mongo.A2TAccessLogValve"
                host="av3ms"
                port="27017"
                dbName="production"
                collName="tomcat-access-logs"
                rotatable="false"
                user="ircop"
                pass="ircop"
                pattern="%a %B %m %s %S %t %U %T %P %{Referer}i %{User-Agent}i %{user}c"
                excludes=".js,.css,jpg,.jpeg,.gif,.png,.bmp,.gif,.ico,.html,.htm,.woff2,.woff,/notification,/bower_components,/userSession,/spring_security_login,/accessLogs,/log"/>
> 


2. Enable (default), logs written to Tomcat logging directory. (note: updated log pattern)
> 
       <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%a %B %m %s %S %t %U %T %P %{Referer}i %{User-Agent}i %{user}c"/>
> 

3. Copy the "a2t-tomcat-valve.jar" to the tomcat/lib directory.
4. Restart Tomcat and watch logs to ensure the new component loads properly.
5. If all is good then access logs should be written to the mongoDB collection (specified above - tomcat-access-logs).


***


## Apache Portable Runtime (APR)
The Apache Portable Runtime is a highly portable library that is at the heart of Apache HTTP Server 2.x. APR has many uses, including access to advanced IO functionality (such as sendfile, epoll and OpenSSL), OS level functionality (random number generation, system status, etc), and native process handling (shared memory, NT pipes and Unix sockets).  The following outlines the procedures for installing and configuring.

1. The following "yum" command installs APR and its dependencies, "yum -y install apr-devel openssl-devel gcc".
2. Please note: When installing in an environment where packages need to be copied over, please ensure the packages mentioned above (and their dependencies) are the correct version for the intended OS version.

***


## Tomcat Native Library for APR
Tomcat can use APR to provide superior availability, performance, and better integration with native server technologies.  The following outlines the procedures for installing and configuring.

1. Shutdown tomcat
2. cd /opt/tomcat/bin
3. tar -xvzf tomcat-native.tar.gz
4. cd tomcat-native-$APR_VER-src/jni/native
5. ./configure --with-apr=/usr/bin/apr-1-config --with-java-home=/usr/java/latest && make && make install
6. Edit the tomcat server.xml file - the "Connector section" (around line 94), comment out the existing "Connector" and add the following.
> 
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11AprProtocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               SSLProtocol="TLSv1.2"
               SSLCertificateFile="/certs/fullchain1.pem"
	           SSLCertificateKeyFile="/certs/privkey1.pem"
               SSLVerifyClient="require"
               SSLCACertificateFile="/tmp/web-init/aicigca.pem"
               SSLPassword="aicigaicig"
               SSLHonorCipherOrder="true"
               SSLCipherSuite="EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:ECDHE-RSA-AES128-SHA:DHE-RSA-AES128-GCM-SHA256:AES256+EDH:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES256-GCM-SHA384:AES128-GCM-SHA256:AES256-SHA256:AES128-SHA256:AES256-SHA:AES128-SHA:DES-CBC3-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4"  />
> 
7. Start up tomcat, check logs to ensure the Connector uses the APR protocol.
8. Please note: If there is an error loading APR then rollback to the prior Connector "Nio protocol".

***
## AICIG.com Tomcat upgrade
The following are the procedures for updating Tomcat to version 8.5.57 from 8.0.28.  Because the target operating system is RedHat-6, certain library's are outside of the package management system and require manual install.
* Install gcc as normal `yum -y install gcc`
* Install OpenSSL from source and just the software package part: https://www.openssl.org/source/ 
```
tar xvzf openssl-1.1.1h.tar.gz
./openssl-1.1.1h/config && make && make install_sw
```

* Ensure correct library path
```
export LD_LIBRARY_PATH=/usr/local/lib:/usr/local/lib64
ldconfig
```

* Install APR and APR-Devel from:
* http://rpm.pbone.net/index.php3/stat/4/idpl/23795006/dir/redhat_el_6/com/apr-1.4.6-2.2.x86_64.rpm.html
* http://rpm.pbone.net/index.php3/stat/4/idpl/23795008/dir/redhat_el_6/com/apr-devel-1.4.6-2.2.x86_64.rpm.html
```
yum -y localinstall apr-1.4.6-2.2.x86_64.rpm apr-devel-1.4.6-2.2.x86_64.rpm
``` 

* Remainder of install is outlined above.

***

## Running Tomcat Unprivileged
The following outlines the steps to configure Tomcat to run as a non-root user.
Please note: change /opt/tomcat to installed location.
1. Create new tomcat group
  `sudo groupadd tomcat`
2. Create new tomcat user 
  `sudo useradd -M -s /bin/nologin -g tomcat -d /opt/tomcat tomcat`
3. Change file ownership for new tomcat user
  `sudo chown tomcat:tomcat -R /opt/tomcat`
4. Restart tomcat service

Configure Iptables or Firewalld

Iptables port redirect.
There are different ways to achieve this, the following is recommended.

mangle - mark all incoming packets with dport 443:
`-A PREROUTING -i eth0 -p tcp -m tcp --dport 443 -j MARK --set-xmark 0x64/0xffffffff`

nat - change destination port for marked packets:
`-A PREROUTING -i eth0 -p tcp -m tcp --dport 443 -m mark --mark 0x64 -j DNAT --to-destination :8443`

filter - accept marked packet with new dport:
`-A INPUT -i eth0 -p tcp -m conntrack --ctstate NEW -m tcp --dport 8443 -m mark --mark 0x64 -j ACCEPT`

Taken from.
https://serverfault.com/questions/540241/iptables-how-to-redirect-all-8443-incoming-and-outgoing-to-443

Firewalld port redirect.
To check firewalld is running or not:
  `systemctl status firewalld`

To add the port forwarding rules:
  `firewall-cmd --permanent --add-forward-port=port=443:proto=tcp:toport=8443`

To active the rules, reload the firewalld rules:
  `firewall-cmd --reload`

To remove the port forwarding rules:
  `firewall-cmd --permanent --remove-forward-port=port=443:proto=tcp:toport=8443`

***


## General Tuning
Performance tuning recommendations.

1. Disable container error reporting (let the a2t application handle errors).  This ensures that server "Error" information will not be propagated to users.  
> 
        <Valve className="org.apache.catalina.valves.ErrorReportValve" showReport="false" showServerInfo="false" />
> 

2. Tomcat 8 warning message upon server start.. Cache.getResource unable to add resource, extend cache.
* Edit conf/context.xml and add.
```
<Resources cachingAllowed="true" cacheMaxSize="1000000" />
```
***
#### Restart Web server (Tomcat)
* login to av3con
* `ssh sysuser@av3web`
* `sudo service tomcat stop`
* `sudo service tomcat start`


#### (If needed) Restart Mongos server
* login to av3con
* `ssh sysuser@av3web`
* `ssh sysuser@av3ms`
* `sudo pidof mongos`
* `sudo service mongos stop` This is to remove the pid file, but does not actually terminate the forked process.
* `sudo kill -9 "The pid from pidof"` Or `sudo killall mongos`
* `sudo service mongos start`
* restart Tomcat if needed

***

* AICIG helper command to find/replace all the cached docker versions of server.xml
  * `find /var/lib/docker -name server.xml -exec cp web-deploy/server.xml {} \;`

***
### References
* https://webhostinggeeks.com/howto/how-to-install-and-update-openssl-on-centos-6-centos-7/
* https://centos.pkgs.org/6/centos-sclo-rh-x86_64/httpd24-apr-devel-1.5.1-1.el6.x86_64.rpm.html
* https://stackoverflow.com/questions/26893297/tomcat-8-throwing-org-apache-catalina-webresources-cache-getresource-unable-to
