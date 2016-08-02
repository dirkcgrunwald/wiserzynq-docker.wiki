Web frontend set up includes nginx, flask and redis server set up as shown in the picture.
![](https://github.com/dirkcgrunwald/wiserzynq-docker/blob/master/images/webfront.png)

**Prepare:**

* create certificate and key files for the web server and store them as domain.crt and domain.key in auth directory.

**Steps:**

* Set up the Redis Server. [Download](http://redis.io/download) ands imply follow the README instructions.

* Run setup script(replace ${ldap_ip} with auth server ip, ${server_dns} with the web server dns name), ${redis_ip} with redis server ip, ${redis_port} with redis service port and ${redis_pass} with redis service password.

    `./setup.sh ${ldap_ip} ${server_dns} ${redis_ip} ${redis_port} ${redis_pass}`

* modify the auth/registry.conf to change the ldap search criterias, e.g. dc=cs,dc=cuboulder.

* run the web frontend
    `./run.sh`
