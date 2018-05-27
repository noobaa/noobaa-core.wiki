## creating a new Ubuntu slave machine
* Create a new Ubunto server (we are using the jenkins-7-group rg on azure)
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
* install build-essential: "apt-get install build-essential"
* install nvm:
* * git clone https://github.com/creationix/nvm.git /opt/nvm
* * mkdir /usr/local/nvm
* * mkdir /usr/local/node
* * chown -R root:dev /usr/local/nvm
* * chmod -R 775 /usr/local/nvm
* * groupadd dev
* * chown -R root:dev /usr/local/nvm
* * chmod -R 775 /usr/local/nvm
* * chown -R root:dev /usr/local/node
* * chmod -R 775 /usr/local/node
* Run "vi /etc/profile.d/nvm.sh" and insert the following lines:
* * export NVM_DIR=/opt/nvm
* * source ${NVM_DIR}/nvm.sh

* Now we need to open root for ssh login:
* * vim /etc/ssh/sshd_config
* * change the "PermitRootLogin" to yes
* * restart the ssh service: "/etc/init.d/ssh restart"

* we are changing the root password to roonoobaa using "passwd"
* create a workspece: 
* * mkdir -p /var/jenkins/workspace/<job name>/logs
* * chmod 777 /var/jenkins/workspace/<job name>

* install nvm:
* * nvm install \<version\>
* * nvm use \<version\>

* mkdir /usr/local/noobaa/
* vim /usr/local/noobaa/.env and add the following:
* * #AZURE
* * AZURE_SUBSCRIPTION_ID=a3556050-2d88-42a4-a4e3-f0a2087edc60
* * CLIENT_ID=199522b3-407d-45eb-b7fb-023d21ab6406
* * APPLICATION_SECRET=JRqvAUh95fF+3aBaz0SJcB21ocTO8+MCtjJ7adg9fhE=
* * DOMAIN=noobaa.com
* * AZURE_STORAGE_CONNECTION_STRING='\<storage key\>'

* mkdir /var/lib/jenkins/
* vim /var/lib/jenkins/bash-login-wrapper
* * #!/bin/sh
* * exec /bin/bash -l "$@"
* chmod 777 /var/lib/jenkins/bash-login-wrapper

## creating a new Centos7 slave machine
* Create a new Centos7 server (we are using the jenkins-7-group rg on azure)
* Run "yum upgrade -y"
* Become a root user by "sudo -i"
* Create a jenkins directory "mkdir /var/jenkins"
* install java:
* * java -version (in order to understand if we have java and what version)
* * yum install java-1.8.0-openjdk
* * java -version
* install git: "yum install git -y"
* install unzip: "yum install unzip -y"
* install Development Tools: `yum groupinstall "Development Tools"`
* install nvm:
* * git clone https://github.com/creationix/nvm.git /opt/nvm
* * mkdir /usr/local/nvm
* * mkdir /usr/local/node
* * chown -R root:dev /usr/local/nvm
* * chmod -R 775 /usr/local/nvm
* * groupadd dev
* * chown -R root:dev /usr/local/nvm
* * chmod -R 775 /usr/local/nvm
* * chown -R root:dev /usr/local/node
* * chmod -R 775 /usr/local/node
* Run "vi /etc/profile.d/nvm.sh" and insert the following lines:
* * export NVM_DIR=/opt/nvm
* * source ${NVM_DIR}/nvm.sh

* Now we need to open root for ssh login:
* * vim /etc/ssh/sshd_config
* * change the "PermitRootLogin" to yes
* * restart the ssh service: "/etc/init.d/ssh restart"

* we are changing the root password to roonoobaa using "passwd"
* create a workspece: 
* * mkdir -p /var/jenkins/workspace/<job name>/logs
* * chmod 777 /var/jenkins/workspace/<job name>

* install nvm:
* * nvm install \<version\>
* * nvm use \<version\>

* mkdir /usr/local/noobaa/
* vim /usr/local/noobaa/.env and add the following:
* * #AZURE
* * AZURE_SUBSCRIPTION_ID=a3556050-2d88-42a4-a4e3-f0a2087edc60
* * CLIENT_ID=199522b3-407d-45eb-b7fb-023d21ab6406
* * APPLICATION_SECRET=JRqvAUh95fF+3aBaz0SJcB21ocTO8+MCtjJ7adg9fhE=
* * DOMAIN=noobaa.com
* * AZURE_STORAGE_CONNECTION_STRING='\<storage key\>'

* mkdir /var/lib/jenkins/
* vim /var/lib/jenkins/bash-login-wrapper
* * #!/bin/sh
* * exec /bin/bash -l "$@"
* chmod 777 /var/lib/jenkins/bash-login-wrapper

## Make the linux as a jenkins slave
* Login to the jenkins (http://noobaa-jenkins.westus2.cloudapp.azure.com:8080)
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


* [Back to jenking menu page](https://github.com/noobaa/noobaa-core/wiki/jenkins-menu)