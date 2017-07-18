## upgrading jenkins:
1. Connect to the jenkins via ssh as root
2. Create download folder if there is none:
* mkdir /downloads
3. Back up the old jenkins.war:
* cp /usr/lib/jenkins/jenkins.war /downloads/jenkins.war.<jenkins current Version\>
4. Download the upgrade:
* wget http://updates.jenkins-ci.org/download/war/<new Jenkins Version\>/jenkins.war
### upgrading:
1. cp /downloads/jenkins.war /usr/lib/jenkins/
2. sudo service jenkins restart

** after the upgrade we need to go and see if any plugins needs upgrade.

## restarting jenkins:
* (jenkins_url)/safeRestart - Allows all running jobs to complete. New jobs will remain in the queue to run after
                              the restart is complete.                 
* (jenkins_url)/restart     - Forces a restart without waiting for builds to complete.

## saving job configuration:
* go to (jenkins_url)/job/<job name\>/config.xml and save the xml





