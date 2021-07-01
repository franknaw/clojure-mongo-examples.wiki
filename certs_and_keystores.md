## From February 2018:
## Overview

The basic requirements are:
* Obtain DoD certificate for A2T server.
* Generate Keystore and Truststore stores for Tomcat.
* Add DoD CA Root certificates to NSS database.
* To Note..
  * Set enhanced key usage.
    * Server Authentication
    * Client Authentication
    * Smartcard logon
  * Also set the additional "Subject Alternative Names".  View the attribute on existing certificate on the CDC.
  * https://www.pkisolutions.com/object-identifiers-oid-in-pki/

## Obtain DoD certificate for A2T server
A new certificate is good for 3 years, typically.
  1. Generate new Private Key and CSR (Certificate Signing Request) for server  
     `openssl req -nodes -newkey rsa:2048 -keyout myserver.key -out myserver.csr`  
     (Replace <myserver> with the relevant server's name.)  Save the .key file in a secure location.
  1. Submit the CSR to the assigned PKI-Equipment Designated Agent, Registration Authority or Local Registration Authority (DA / RA / LRA)
  1. The Agent will submit the CSR and once approved and signed, the agent will send the signed certificate or email the relevant information to obtain the signed certificate.

## Generate Keystore and Truststore stores for Tomcat.
    * To determine the subject/issuer of an x509 certificate (usually *.cer), use the following:  
      `openssl x509 -in filename.cer -text | grep -iE 'subject:|issuer:'`
The signed certificate usually arrives as two BASE64 encoded certificate forms along with accompanying clear text describing the certificate details.  The two are forms are an x509 certificate containing the signed public certificate only, and a PKCS7 form that contains the same certificate and the complete Certificate Authority (CA) chain certificates, all extractable as x509 certificates.  Typically this form contains 4 certificates: 1 public key and 3 CA certificates.  Name the file like `myserver.txt`.
###  1. Extract all (four) certificates from the PKCS7 BASE64 form:
    * Put the second, larger BASE64 form in a new file named `myserver.pkcs7` with `-----BEGIN ...` on the first line and `-----END ...` on the last line terminated by a new line.
    * Run `openssl pkcs7 -in myserver.pkcs7 -noout -print_certs -out myserver_CA.pem`  
      This will put all (four) x509 certificates in one -out file.
    * Separate the one x509 certs into separate x509 files.  
      This code will split it one file per cert named `cer-file-<n>.cer`, where <n> increments from 1.  
      `awk '/subject=/{n++}{print > "cer-file-" n ".cer"}' myserver_CA.pem`
    * Rename the files to reflect the contents like `myserver.cer`, `CA-root.cer`, `CA-int.cer`, `CA-sub.cer`.
    * Concatenate CA certs into the CA-chain.  `cat CA-sub.cer CA-int.cer CA-root.cer > CA-chain.cer`
###  2. Generate keystore: (myserver-keystore-YYYYMMDD.p12)  
    Replace all occurrences of `myserver` with actual server name, and `YYYYMMDD` with the date the cert was signed.  
    Replace the string `StrongPassword` with a secure, strong password.
    * `openssl pkcs12 -export -in myserver.cer -inkey myserver.key -CAfile CA-chain.cer -caname root -name mayserver -out temp.p12 -password pass:changeit`  to create temporary PKCS12 file.
    * `keytool -importkeystore -srckeystore temp.p12 -srcstoretype pkcs12 -srcstorepass changeit -alias myserver -desstoretype pkcs12 -deststorepass StrongPassword -destkeypass StrongPassword -destkeystore myserver-keystore-YYYYMMDD.p12`
    * Remove temp.p12.
###  3. Generate truststore: (myserver-truststore-YYYYMMDD.p12)
    Replace all occurrences of `myserver` with actual server name, and `YYYYMMDD` with the date the cert was signed.  
    Replace the string `StrongPassword` with a secure, strong password.  
    Use appropriate aliases for the certificates, based on the actual certificate info.
    * Do this only if you have self-signed certificates for testing.  
      `keytool -importcert -file selfca.cer -alias selfca -keystore myserver-truststore-YYYYMMDD.p12 -storetype PKCS12 -storepass StrongPassword -trustcacerts -noprompt`
    * `keytool -importcert -file myserver.cer -alias myserver -keystore myserver-truststore-YYYYMMDD.p12 -storetype PKCS12 -storepass StrongPassword -trustcacerts -noprompt`
    * `keytool -importcert -file CA-sub.cer -alias NSS-DOD-SW-CA-4 -keystore myserver-truststore-YYYYMMDD.p12 -storetype PKCS12 -storepass StrongPassword -trustcacerts -noprompt`
    * `keytool -importcert -file CA-int.cer -alias NSS-DOD-INTERMEDIATE-2 -keystore myserver-truststore-YYYYMMDD.p12 -storetype PKCS12 -storepass StrongPassword -trustcacerts -noprompt`
    * `keytool -importcert -file CA-root.cer -alias NSS-DOD-ROOT-2 -keystore myserver-truststore-YYYYMMDD.p12 -storetype PKCS12 -storepass StrongPassword -trustcacerts -noprompt`

## Add DoD CA Root certificates to NSS database.
    * Download CA Root PKCS7 bundle from SIPR iase.disa.smil.mil  See Resources below.
    * Download NSSdb-CertLoader and unpack.
    * Install into NSSdb
    * Install certificates into truststore

## Resources:
* PKI CA Certificate Bundles: PKCS#7 (download from SIPR site iase.disa.smil.mil Need DoD and SIPR .zip files)
* NSSdbCertloader for Linux tool  (On SIPR site, under Tools)
* CRLAutoCache for Linux utility (On SIPR Site, under Tools)
* ALLCRL.zip  (from crl.disa.smil.mil)

## References:
From Site: iase.disa.mil/pki-pke/  Left-side-bar: Tools
* Red Hat Enterprise Linux: Configuring Local Smart Card Logon  
    URI: powhatan.iiie.disa.mil/pki-pke/function_pages/downloads/unclass-rg-red_hat_enterprise_linux_local_scl-20150714.PDF
* Obtaining and Installing a DoD PKI Certificate in a Java Keystore  
    URI: powhatan.iiie.disa.mil/pki-pke/landing_pages/downloads/unclass-fouo-rg_obtaining_pkicert_dodserver.pdf
* NSSdb Certloader for Linux User Manual (and accompanying tool)  
   URI: powhatan.iiie.disa.mil/pki-pke/landing_pages/downloads/unclass-rg-nssdb-linux-certloader-user-manual-07092015.pdf
* CRL AutoCache Linux Guide (and the accompanying tool)  
   URI: powhatan.iiie.disa.mil/pki-pke/downloads/unclass-pke_rg_crlautocachelinux_nipr_sipr.pdf
* OpenSSH Public Key Authentication on Linux  
   URI: powhatan.iiie.disa.mil/pki-pke/function_pages/downloads/unclass-rg-open_ssh_public_key_authentication_20160217.pdf
* Obtaining a PKI Certificate for a DoD Server  
   URI: powhatan.iiie.disa.mil/pki-pke/landing_pages/downloads/unclass-fouo-rg_obtaining_pkicert_dodserver.pdf
* Java Keystore: Obtaining a DoD PKI Certificate  
   URI: powhatan.iiie.disa.mil/pki-pke/landing_pages/downloads/unclass-rg-obtaining-dod-pki-cert-for-java-keystore.pdf
* Obtaining a PKI Certificate for a DoD Server  
   URI: powhatan.iiie.disa.mil/pki-pke/landing_pages/downloads/unclass-fouo-rg_obtaining_pkicert_dodserver.pdf

## Notes From April 2017:
## Overview
Subsequent to prior efforts below from 2015, the following steps to install latest certs for Tomcat on CDC:

The following steps are for creating a java keystore for tomcat. Once complete, tomcat can be configured to use it via the conf/server.xml file. For the CDC, this process depended on us first being given 3 certificate files for the web server. These 3 files came from the certificate authority and represent our certificate chain: a cert for our machine, an intermediate cert, and a root cert.

    1. In preparation of step 2, concatenate all 3 files from the cert chain into one file. Let's refer to it as caroot.crt
    cat root.cer intermediate.cert local.cer > caroot.crt

    2. Create a .pk12 file that will be later converted to a java keystore. Be sure to provide a password for the .pk12 file. For consistency, use the same password for each step of this process.
    openssl pkcs12 -export -in [path to SSL cert for machine] -inkey [path to machine's private key] -out keystore.p12 -name localhost -CAfile [path to caroot.crt from step 1] -chain -caname root

    3. Import the pk12 file into a java keystore file
    keytool -importkeystore -deststorepass [password] -destkeypass [password] -destkeystore [path to dest jks file] -srckeystore [path to .pk12 file from step 2] -srcstoretype PKC12 -srcstorepass [password] -alias localhost

    4. Now that we have a jks file with our private key we can add in the intermediate and root certs from step 1. This might be overkill because they should known from the cert chain but we did this on the CDC. ..
    keytool -importcert -keystore [path to jks file from step 3] -file [path to intermediate cert file] -alias [provide an alias]
    keytool -importcert -keystore [path to jks file from step 3] -file [path to root cert file] -alias [provide an alias]

## Notes From December 2015:
## Overview

This page is a short guide to creating new certificates and a keystore for the project. A bash script has been created that will create a certificate authority, client certificates, and a keystore.

## Important Files

1. **gen-certs-and-keystore.bash**
   - This is the all inclusive script that has made life worth living again. The simple command of:

         ./gen-certs-and-keystore.bash

         will create everything you need for this process. In whatever directory you choose to run this script, the keystore and certificate authority files will be placed in this directory. One other directory will be made called "client" that contains every client certificate specified in users.txt.

2. **users.txt**
    - This file contains usernames and emails for the bash script. For each username in this file, the necessary client certs are made for it. The format of the file is username;username@gmail.com.

3. **serverdefaults.txt**
    - This file contains the necessary information to complete the certificate authority portion of the bash script. You can specify items such as state, city, organization, and common name. You can also change the challenge password in this file. The challenge password is required when importing a client certificate (the .p12 file) to your browser.

## The Process

1. Create a directory named certs
2. Copy the contents of a2t-clj/resources/certs/cert-creation into your certs directory
    - cp   -r   a2t-clj/resources/certs/cert-creation/    path/to/your/certs/
3. If necessary, modify users.txt to have the username;email that you desire. users.txt define all the client certs that will be created.
4. If necessary, modify serverdefaults.txt to include the information you desire for the certificate authority. This mostly includes unimportant fields like state, city, company, etc.. However, the challenge password is also included in this file, so if you would like to set a new password to certify the CA you can change it here.
5. Replace the certs directory in a2t with the certs directory you just made.
   -  mv     path/to/your/certs     a2t-clj/resources/certs
6. (For Mac users) Open your Keychain Access (Finder->Applications->Utilities->Keychain Access) and File->Import Items
   - Go into the a2t-clj/resources/certs/client directory and add all *.p12 files you would need. This is the only file you need to make those accounts an option, so you don't have to worry about the other files related to a particular username.
7. If using Firefox -- Open Firefox and go to Preferences->Advanced->Certificates.
    - Uncheck the box that says "Query OCSP responder servers to confirm the current validity of certificates"
    - Click "View Certificates"
    - Go to the "Your Certificates" tab and click "Import..."
    - Add the *.p12 file just as you did in step 6

Close whatever browser you are using and reopen it. You should be prompted to choose a certificate the next time you log into the application.

## Other info

###  Note for config template
* openssl req -new -key usercert.key -out usercert.csr -config usercert.cnf
```
oid_section = OIDs

[ OIDs ]

# This uses the short name of the template:
certificateTemplateName = 1.3.6.1.4.1.311.20.2

# Use this instead if you need to refer to the template by OID:
# certificateTemplateOID = 1.3.6.1.4.1.311.21.7  

  [ req ]

prompt             = no
string_mask        = default

# The size of the keys in bits:
default_bits       = 2048
distinguished_name = req_dn
req_extensions     = req_ext

[ req_dn ]

# Note that the following are in 'reverse order' to what you'd expect to see in
# Windows and the numbering is irrelevant as long as each line's number differs.

# Domain Components style:
# Server name:
# 2.DC = com
# 1.DC = example
# commonName = Acme Web Server

# Locality style:
# countryName = GB
# stateOrProvinceName = London
# localityName = Letsby Avenue
# organizationName = Acme
# organizationalUnitName = IT Dept
# organizationalUnitName = Web Services
# commonName = Acme Web Server

# Or traditional org style:
countryName = GB
organizationName = Acme
organizationalUnitName = IT Dept
2.organizationalUnitName = Web Services
commonName = Acme Web Server

[ req_ext ]

#basicConstraints=critical,CA:TRUE

# This requests a certificate using the 'CustomUserOffline' template.  Check with the CA for the correct name to use,
# or alternatively comment it out and let the CA apply it:
certificateTemplateName = ASN1:PRINTABLESTRING:CustomUserOffline

subjectAltName = @alt_names

[alt_names]
# To copy the CN (in the case of a DNS name in the CN) use:
# DNS = ${req_dn::commonName}
DNS.1 = www.example.com
DNS.2 = example.com
```