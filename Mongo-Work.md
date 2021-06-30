### Mongo SSL Work
* https://github.com/franknaw/clojure-mongo-examples/wiki/Mongo-SSL-Work

### Mongo Syslog Work
* https://github.com/franknaw/clojure-mongo-examples/wiki/Mongo-SysLog-Work

### Mongo helper scripts
* https://github.com/franknaw/clojure-mongo-examples/wiki/Mongo-Helper-Bash-Commands

***

### Upgrade path for MongoDB from 3.2 to 4.2 (Standalone)
* Download Binaries for 3.4
* Stop Mongo, replace binaries and then start Mongo.
* Update compatibility version `db.adminCommand( { setFeatureCompatibilityVersion: "3.4" } )`

* Download Binaries for 3.6
* Stop Mongo, replace binaries and then start Mongo.
* Update compatibility version `db.adminCommand( { setFeatureCompatibilityVersion: "3.6" } )`

* Download Binaries for 4
* Stop Mongo, replace binaries and then start Mongo.
* Update compatibility version `db.adminCommand( { setFeatureCompatibilityVersion: "4.0" } )`

* Download Binaries for 4.2
* Stop Mongo, replace binaries and then start Mongo.
* Update compatibility version `db.adminCommand( { setFeatureCompatibilityVersion: "4.2" } )`

* To check current compatibility `db.adminCommand( { getParameter: 1, featureCompatibilityVersion: 1 } )`

***
### Standalone to Replica Set

* Shut down the standalone mongod instance.
* `mongod --port 27018 --dbpath /data/db-rs0 --replSet rs0 --bind_ip <host or ip to replset>`
* Connect a mongo shell to the mongod instance and issue this command. `rs.initiate()`
* To view replica set configuration. `rs.conf()`
* To check status of replica set. `rs.status()`


***
### Architecture
#### Existing stack
![Existing Stack](https://github.com/franknaw/clojure-mongo-examples/blob/master/src/resources/a2t-stack.png)


#### Proposed stack (Step 1)
This will require moving the Web stack to server MP2 due to insufficient drive space for running a local Mongod.  The Web server will then be reprovisioned to Con2 and used as a second development server.
The following procedure will outline the steps needed for this task with minimal downtime. 
* Copy/Setup Tomcat on MP2.  Start Tomcat and ensure it runs without errors.
* Perform a Mongo backup.
* Restart Mongo as standalone on MP2.  MP2 is a replset of production.  Will need to run the Mongo user setup script to create the user access.
* Configure Tomcat to use this DB and not Mongos.
* If all is good then proceed to swap IP's, Host, DNS, Gateway, firewall and init.d scripts.
* Test Web, if good then reboot systems and ensure all is working.
* Provision MP3 (the other production node) as a replset for the new production Mongod instance.
* Create two new production Mongos instance on existing Archive server instances.
* Update the config DB and change the production nodes to point to the new instances on Archive servers.
   

![Proposed stack (Step 1)](https://github.com/franknaw/clojure-mongo-examples/blob/master/src/resources/a2t-stack-new-step1.png)


#### Proposed PG stack (Step 2)
![Proposed stack (Step 2)](https://github.com/franknaw/clojure-mongo-examples/blob/master/src/resources/a2t-stack-new-step2.png)



#### Proposed PG stack (Step 3)
![Proposed stack (Step 3)](https://github.com/franknaw/clojure-mongo-examples/blob/master/src/resources/a2t-stack-new-step3.png)

***
### Cluster work
* Added production nodes to both archive nodes DP1 and DP3.
* The following was ran on the primary production node.
```
./mongo --port 27017
rs.add({"host":"av3dp1:27018", "arbiterOnly":false, "buildIndexes":true, "hidden":false, "priority":1, "votes":1})
rs.add({"host":"av3dp3:27018", "arbiterOnly":false, "buildIndexes":true, "hidden":false, "priority":1, "votes":1})
```
* The following setup was performed to add the new service
  * Edit firewall to allow port 27018
  * Make directory /data/dbp with user/group mongod
  * Make directory for logging /var/log/mongodb-p with user/group mongod
  * Create/copy mongod init script, change for new process.  Add this to startup chkconfig
    * `/opt/mongo/bin/mongodb --port 27018 --replSet rs2 --dbpath /data/dbp --fork --logpath /var/log/mongodb-p/mongod.log --logRotate rename`

* To see member config `rs.config()`
* To see member status `rs.status()`
* To remove a member `rs.remove(hostname)`

* Mongo Cluster RH6 Implementation
  * AV3MS Mongos Server
  * AV3MA Mongos Arbiter
  * AV3MP2 Production Primary
  * AV3MP3 Production Secondary
  * AV3MP1 Staging Primary
  * AV3DP2 Staging Secondary
  * AV3DP1 Archive Primary / Production Primary
  * AV3DP3 Archive Secondary / Production Secondary
  * AV3MC1 Config 
  * AV3MC2 Config 
  * AV3MC3 Config  

***

### References
* https://docs.mongodb.com/manual/release-notes/4.0-upgrade-standalone/ 
* https://repo.mongodb.org/yum/redhat/
* https://docs.mongodb.com/manual/release-notes/3.4-upgrade-standalone/
* https://docs.mongodb.com/manual/release-notes/3.4-upgrade-sharded-cluster/
* https://docs.mongodb.com/manual/tutorial/convert-standalone-to-replica-set/
* https://docs.mongodb.com/manual/tutorial/expand-replica-set/
* https://wiki.postgresql.org/wiki/Streaming_Replication
* https://www.digitalocean.com/community/tutorials/how-to-set-up-physical-streaming-replication-with-postgresql-12-on-ubuntu-20-04
* https://hevodata.com/learn/postgres-wal-replication/
* https://www.pgpool.net/docs/latest/en/html/intro-whatis.html
