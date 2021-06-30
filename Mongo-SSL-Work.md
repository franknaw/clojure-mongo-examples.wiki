### Setup SSL on Mongo
This configuration will allow both SSL and Non-SSL connections to MongoDB.

* Generate self signed certificate
```
openssl req -newkey rsa:2048 -new -x509 -days 365 -nodes -out mongodb-cert.crt -keyout mongodb-cert.key
cat mongodb-cert.key mongodb-cert.crt > mongodb.pem

```

* Edit /etc/mongod.conf and add the following.
```
net:
  ssl:
    mode: allowSSL
    PEMKeyFile: /etc/ssl/mongodb.pem
    #CAFile: /etc/ssl/rootCA.pem -- note this will enforce the use of a client certificate.

```

### Configure web application to utilize Mongo SSL
* Edit project.clj and update the following JVM options.
```
  :jvm-opts ["-Djavax.net.ssl.trustStore=/some/location/mongocacerts"]

```
* Note. The generated Java keystore may need to be added to the default JVM keystore. `/usr/lib/jvm/*`
* Also see `java-cert-importer.sh` in A2T-CLJ.
* Install a certificate from host.
* `sudo ./java-cert-importer.sh example.com`
* Remove a certificate from host.
* `sudo ./java-cert-importer.sh example.com --delete`



* Edit db.clj and update the following adding :ssl-enabled.
```
opts (m/mongo-options
              {:threads-allowed-to-block-for-connection-multiplier 300 :ssl-enabled true})
```
* Generate a trusted certificate authority file from the Mongo certificate.
* Use the InstallCert.java file to connect to Mongo and generate the CA file.
* This program has been included in A2T-CLJ.
* Run `lein javac` to compile.
* CD to target/classes and run the following.
```
java a2t4j.certs.InstallCert av3ms:27017

```
* The program generates a file called `jssecacerts`.  Rename it to `mongocacerts` and include it in the jvm-opts path shown above.


***
### Commands for generated CA, Server and Client certificates.
* Create private key
* `openssl genrsa -out rootCA.key 2048`
* To enable password procted add `-des3`
* Self sign certificate
* `openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.pem`
* Create server certificate - for each server.
* `openssl genrsa -out mongodb.key 2048`
* Generate signing request
* `openssl req -new -key mongodb.key -out mongodb.csr`
* set common name (CN) to URL for access server.
* Sign the CSR with the CA root key.
* `openssl x509 -req -in mongodb.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out mongodb.crt -days 500 -sha256`\
* Create PEM file
* `cat mongodb.key mongodb.crt > mongodb.pem`
* Using TLS with the mongo shell
* `mongo --ssl --sslCAFile /etc/ssl/ca.pem --sslPEMKeyFile /etc/ssl/client.pem --host host.example.com`

***


### References
* https://docs.mongodb.com/v3.2/tutorial/configure-ssl/
* https://docs.mongodb.com/v3.2/reference/configuration-options/
* https://medium.com/mongoaudit/how-to-enable-tls-ssl-on-mongodb-d973a92cefa6
* https://github.com/escline/InstallCert
* http://mongodb.github.io/mongo-java-driver/3.0/driver/reference/connecting/ssl/
* https://stackoverflow.com/questions/42300169/connecting-to-mongodb-with-ssl-from-java-app
* https://docs.oracle.com/cd/E35976_01/server.740/es_admin/src/tadm_ssl_convert_pem_to_jks.html
* https://www.mysoftkey.com/mongodb/how-to-install-mongodb-3-2-in-centos-6-5-or-redhat-enterprise-linux/
* https://medium.com/@rajanmaharjan/secure-your-mongodb-connections-ssl-tls-92e2addb3c89
* https://stackoverflow.com/questions/6908948/java-sun-security-provider-certpath-suncertpathbuilderexception-unable-to-find
* https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html



