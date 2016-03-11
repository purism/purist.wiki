Upgrade System

    apt-get update && sudo apt-get -u dist-upgrade
    reboot

Install LDAP ([techmint](http://www.tecmint.com/install-openldap-server-and-administer-with-phpldapadmin-in-debianubuntu/))

    apt-get install slapd ldap-utils
    apt-get install ldap-utils

    vi /etc/ldap/ldap.conf

***

    #
    # LDAP Defaults
    #

    # See ldap.conf(5) for details
    # This file should be world readable but not world writable.

    #BASE	dc=example,dc=com
    #URI	ldap://ldap.example.com ldap://ldap-master.example.com:666
    BASE	dc=puri,dc=st
    URI	ldap://localhost ldap://localhost:666

    #SIZELIMIT	12
    #TIMELIMIT	15
    #DEREF		never

    # TLS certificates (needed for GnuTLS)
    TLS_CACERT	/etc/ssl/certs/ca-certificates.crt

***

    dpkg-reconfigure slapd

***

    Omit OpenLDAP server configuration? No
    DNS domain name: test.purist.puri.st
    Organization name? Purism
    Administrator password: PASSPHRASE
    Confirm password: PASSPHRASE
    Database backend to use: MDB
    Do you want the database to be removed when slapd is purged? Yes
    Move old database?
    Allow LDAPv2 protocol? No

***