## Penetration Testing Findings and Mitigation
The [OWASP ZAP](https://owasp.org/www-project-zap/) scanner was used to test the A2T website for known vulnerabilities. 
[Initial Scan Report](https://github.com/franknaw/clojure-mongo-examples/blob/master/files/aicig-net-scan.zip), [Mitigation Scan Report](https://github.com/franknaw/clojure-mongo-examples/blob/master/files/aicig-scan-8.zip).

### Set X-Frame-Options response header to prevent clickjacking attack.
* Edit conf/web.xml and add the following.

```
   <filter>
        <filter-name>httpHeaderSecurity</filter-name>
        <filter-class>org.apache.catalina.filters.HttpHeaderSecurityFilter</filter-class>
        <async-supported>true</async-supported>
        <init-param>
          <param-name>antiClickJackingEnabled</param-name>
          <param-value>true</param-value>
        </init-param>
        <init-param>
          <param-name>antiClickJackingOption</param-name>
          <param-value>DENY</param-value>
        </init-param>
   </filter>
   <filter-mapping> 
        <filter-name>httpHeaderSecurity</filter-name> 
        <url-pattern>/*</url-pattern>
   </filter-mapping>
```

### Set cookie attributes secure and http-only flags to true, and same-site to strict.
* For JSESSIONID cookie edit A2T-CLJ web.xml and add the following.
```
  <session-config>
    <cookie-config>
      <http-only>true</http-only>
      <secure>true</secure>
    </cookie-config>
  </session-config>
```

* For A2T application, edit response.clj and add the following.
```
  :cookies {"user" {:value (:username to-render) :path "/"
                        :secure true :http-only true :same-site :strict}}
```

* Add SameSite cookie atrribute to JSESSIONID, add the following to conf/context.xml.  Works with Tomcat versions 8.5+
```
<Context>
   <CookieProcessor sameSiteCookies="strict" />
</Context>
```

***

### Dracut FIPS Installation
* Has been installed on: dp1,dp2,dp3,mc1,mc2,mc3,web,ms,ma,mp1,mp2,mp3,con,file
* Check if FIPS is enabled
```
cat /proc/sys/crypto/fips_enabled
0 = not enabled
1 = enabled
```
* Check if prelinking is turned on.  May need to install prelink. RPM needs to be downloaded and installed.
* prelink.x86_64 0:0.4.6-3.1.el6_4 -> onsite need version for 6_10
```
vi /etc/sysconfig/prelink

Change
PRELINKING=yes
to
PRELINKING=no
```
* Undo all current prelinking ` prelink -ua `
* Install dracut-fips RPM
```
# yum install dracut-fips
Loaded plugins: fastestmirror
Setting up Install Process
Loading mirror speeds from cached hostfile
 * base: repos-va.psychz.net
 * extras: mirror.wdc1.us.leaseweb.net
 * updates: mirrors.seas.harvard.edu
Resolving Dependencies
--> Running transaction check
---> Package dracut-fips.noarch 0:004-411.el6 will be installed
--> Processing Dependency: hmaccalc for package: dracut-fips-004-411.el6.noarch
--> Running transaction check
---> Package hmaccalc.x86_64 0:0.9.12-2.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

============================================================================================================================================
 Package                             Arch                           Version                              Repository                    Size
============================================================================================================================================
Installing:
 dracut-fips                         noarch                         004-411.el6                          base                          38 k
Installing for dependencies:
 hmaccalc                            x86_64                         0.9.12-2.el6                         base                          22 k

```
* Rebuild initramfs.  "initial RAM file system" ` dracut -f  `
* Find device path of /boot 
``` 
df /boot
Filesystem     1K-blocks  Used Available Use% Mounted on
/dev/sda1         487652 31609    430443   7% /boot
 ```
* Edit `/etc/grub.conf`
```
Add in the "fips=1" and "boot=/dev/***" lines to the kernel command line 
Example:
kernel /vmlinuz-2.6.32-754.el6.x86_64 ro root=/dev/mapper/VolGroup-lv_root rd_NO_LUKS LANG=en_US.UTF-8 rd_NO_MD rd_LVM_LV=VolGroup/lv_swap SYSFONT=latarcyrheb-sun16 crashkernel=auto rd_LVM_LV=VolGroup/lv_root  KEYBOARDTYPE=pc KEYTABLE=us rd_NO_DM rhgb quiet fips=1 boot=/dev/sda1 
```
* Reboot OS
* If boot fails use "F12" key and edit the boot loader removing fips=1
***

### IPv6 Mitigation ip6tables
```
*filter
:INPUT DROP [0:0]
COMMIT
```
* `sysctl -a`
* /etc/sysctl.conf
* `sysctl -w net.ipv6.conf.default.accept_redirects=0`
* Apply changes `sysctl -p`

### Forward root mail using aliases
* `postconf alias_maps`
* `postmap -q root /etc/aliases`
* `vi /etc/aliases`  add..
```
 root: system@mydomain.com, system2@mydomain.com
```
* `newaliases`
* `service postfix restart`
### Forward root mail using .forward
*  `vi /root/.forward` add..
```
system@mydomain.com
```
* `service postfix restart`

***
* Do we need SNMP - Simple Network Management Protocol??

***
* Java RPM's java,devel,headless,tzdata

***

### Application Encryption

* person
* personnel-assigned
  * `"foo" : { "$binary" : "2/vhpkl5Wi6f6cBqVOOy5Q==", "$type" : "00" },`
```
(ns a2t-clj.crypto
  (:import [java.security Key]
           [javax.crypto Cipher]
           [javax.crypto.spec SecretKeySpec]))

(defn- ^Key secret
  [^String s]
  (SecretKeySpec. (.getBytes s) "AES"))

(defn ^bytes encrypt
  [^String s ^String key]
  (let [cipher (doto (Cipher/getInstance "AES/ECB/PKCS5Padding")
                 (.init Cipher/ENCRYPT_MODE (secret key)))]
    (.doFinal cipher (.getBytes s "UTF-8"))))

(defn ^String decrypt
  [^bytes buf ^String key]
  (let [cipher (doto (Cipher/getInstance "AES/ECB/PKCS5Padding")
                 (.init Cipher/DECRYPT_MODE (secret key)))]
    (String. (.doFinal cipher buf) "UTF-8")))
```
* Encryption key comes from config 
  * `(def encrypt-pwd (env :a2t-encrypt-pwd))`
  * `:a2t-encrypt-pwd "kfg47d1er22lhh5"`
* Our implementation of "javax.crypto.cipher" uses AES cipher with ECB mode of operation and PKCS5 padding scheme.
* Cipher transformation `AES/ECB/PKCS5Padding` From java docs. `AES/ECB/NoPadding (128)` - 128 bits
* https://docs.oracle.com/javase/8/docs/api/javax/crypto/Cipher.html 
* In contrast, SSH keygen defaults to `2048-bit RSA key`

***

### References
* https://datalocker.com/fips-140-2-levels-explained/
* https://webhostinggeeks.com/howto/how-to-install-and-update-openssl-on-centos-6-centos-7/
* https://www.thegeekdiary.com/how-to-enable-ipv6-on-centos-rhel-6/
* https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/security_guide/sect-security_guide-federal_standards_and_regulations-federal_information_processing_standard
* https://geekpeek.net/reset-file-permissions/
* https://stackoverflow.com/questions/32123536/how-do-i-display-file-permissions-of-rpm-internal-contents
* https://www.cyberciti.biz/tips/reset-rhel-centos-fedora-package-file-permission.html
* https://www.thegeekdiary.com/centos-rhel-6-how-to-disable-ipv6/
* https://www.javaprogramto.com/2018/09/adding-http-strict-transport.html
* https://community.microfocus.com/t5/Identity-Manager-Tips/Enabling-HTTP-Strict-Transport-Security-HSTS-for-Tomcat-8/ta-p/1776810
* https://stackoverflow.com/questions/27541755/add-hsts-feature-to-tomcat
