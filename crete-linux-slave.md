## creating a new Ubuntu slave machine
* Create a new Ubunto server (we are using the jenkins-group rg on azure)
* Become a root user by "sudo -i"
* Create a jenkins directory "mkdir /var/jenkins"
* install java:
* * java -version
* * apt-get install oracle-java8-installer
* * add-apt-repository ppa:webupd8team/java
* * apt-get update
* * apt-get install oracle-java8-installer
* * java -version
* install git: "apt-get install git"
* install unzip: "apt-get install unzip"
* Now we need to open root for ssh login:
* * vim /etc/ssh/sshd_config
* * change the "PermitRootLogin" to yes
* * restart the ssh service: "/etc/init.d/ssh restart"

* we are changing the root password to roonoobaa using "passwd"

## Make the linux as a jenkins slave
* Login to the jenkins (http://13.66.231.72:8080/)
* Go to "Jenkins -> Nodes"
* Press on "new node"
* Type the node name and choose "Permanent Agent"
* Press OK
* On the "Remote root directory" type "/var/jenkins"
* On "Launch method" choose "Lunch slave agent via SSH"
* Insert the `internal` ip
* On "Credentials" choose root
* Change the authentication method to "Non verify verification strategy" 
* Save