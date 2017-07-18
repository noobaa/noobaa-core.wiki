vitaly is the noobaa server machine that the jenkins use as slave, and it runs the job of the unitests
vitaly is called by the MDserver job and only running if the branch was master.
 
## creating a new vitaly slave machine
* Create a noobaa server (we are using the jenkins-vitaly rg on azure)
* Become a root user by "sudo -i"
* Create a jenkins directory "mkdir /var/jenkins"
* install java "yum install java"
* Now we need to open root for ssh login:
* * vim /etc/ssh/sshd_config
* * change the "PermitRootLogin" to yes
* * restart the ssh service: "service sshd restart"

* we are changing the root password to roonoobaa using "passwd"
