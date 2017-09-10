
# Install jenkins:

* Get the jenkins repro "wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo"
* Import "sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key"
* Install jenkins: "yum install jenkins"
* Install java: "yum install java"
* Check that java is installed: "java -version"
* Check that there is no firewall: "firewall-cmd --list-all"