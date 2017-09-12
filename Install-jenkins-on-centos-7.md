
# Install jenkins:

* Get the jenkins repro "wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo"
* Import "sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key"
* Install jenkins: "yum install -y jenkins"
* Install java: "yum install -y java"
* Install git "yum install -y git"
* Install gcc "yum install -y gcc"
* Install nvm:
* * git clone https://github.com/creationix/nvm.git /opt/nvm
* *
* *
* Check that java is installed: "java -version"
* Check that there is no firewall: "firewall-cmd --list-all"

* make sure that port 8080 is open in the firewall.
* login to the jenkins URL with port 8080 

## Unlock Jenkins:

To ensure Jenkins is securely set up by the administrator, a password has been written to /var/lib/jenkins/secrets/initialAdminPassword.

run "less /var/lib/jenkins/secrets/initialAdminPassword" and pass the password into the jenkins.

* run the Getting Started.

## Connect jenkins into github:
* [Connect jenkins into github](https://github.com/noobaa/noobaa-core/wiki/Connect-jenkins-into-github)

## Back to jenkins menu page
* [Back to jenkins menu page](https://github.com/noobaa/noobaa-core/wiki/jenkins-menu)