vitaly is the noobaa server machine that the jenkins use as slave, and it runs the job of the unitests
vitaly is called by the MDserver job and only running if the branch was master.
currently vitaly ip is: 52.191.139.95
 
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
* [bash login wrapper](https://github.com/noobaa/noobaa-core/wiki/bash-login-wrapper)

## Make vitaly as a jenkins slave
* Login to the jenkins (http://13.66.231.72:8080/)
* Go to "Jenkins -> Nodes"
* Press on "new node"
* Type the node name and choose "Permanent Agent"
* Press OK
* On the "Remote root directory" type "/var/jenkins"
* On "Launch method" choose "Lunch slave agent via SSH"
* On "Credentials" choose root
* Change the authentication method to "Non verify verification strategy" 
* Save

## Back to jenkins menu page
* [Back to jenkins menu page](https://github.com/noobaa/noobaa-core/wiki/jenkins-menu)