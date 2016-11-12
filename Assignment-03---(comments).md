1. On Guest Ubuntu: Install and configure MySql 5.6 (more details, why 5.6)
***

* on VM run: sudo apt-get install virtualbox-guest-dkms
* change network to bridge in VM settings
* run ifconfig in cli on VM > get local IP address
* run: sudo apt-get install ssh openssh-server
* setup ssh login from host to VM w/o authentication > http://www.linuxproblem.org/art_9.html
* install MySql 5.6 > https://russianautomation.slack.com/archives/i_m_stuck_please_help/p1478935391000599

2. On the host OS: install mySql Workbench (it has to be able to connect to DB after we're done with 1)

    Note: use '123' as a password (quotes omitting) in order to have the same env across all of us.

3. In mySql: Create Schema (db) "bugs". Create user "bugs" and grant him all the rights for the schema "bugs". Yes, password to identify user by is "123" :)

3*. On Guest Ubuntu: Install Bugzilla and Testopia. Resolve all the perl libraries missing dependencies in the process. 

* Bugzilla  (bugzilla 5.0.3)

***

    http://askubuntu.com/questions/61935/how-do-i-install-bugzilla

    https://bugzilla.readthedocs.io/en/5.0/installing/linux.html

    https://bugzilla.readthedocs.io/en/5.0/installing/apache.html#apache

* Testopia > https://github.com/bugzilla/extensions-Testopia

Configure Bugzilla to use db "bugs" created above. NOTe: It is OK to use prepackaged tarballs if you prefer.

***

4*. If you are bored and feeling mighty afterwards:

4.1 On the Guest Ubuntu: Install Postfix

4.2 On the Guest Ubuntu: install Dovecot

***
http://www.xenlens.com/debian-wheezy-mail-server-postfix-dovecot-sasl-mysql-postfixadmin-roundcube-spamassassin-clamav-greylist-nginx-php5/

***

PLEASE: Save yourself a time, make a snapshot of your Guest machine in Virtual Box.

1. if you get lost, you can always roll back to safety.

2. You can cheat and share images with installed software with each other.

2.A. Don't forget to create a generic user for that :) I'm sure you don't want to share your favorite password.