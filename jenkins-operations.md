## upgrading jenkins
*  [upgrading jenkins](https://github.com/noobaa/noobaa-core/wiki/Jenkins-upgrade)

## restarting jenkins:
* (jenkins_url)/safeRestart - Allows all running jobs to complete. New jobs will remain in the queue to run after
                              the restart is complete.                 
* (jenkins_url)/restart     - Forces a restart without waiting for builds to complete.

## jenkins quiet time:
* (jenkins_url)/quietDown - Preventing New jobs
* (jenkins_url)/cancelQuietDown - Stop preventing New jobs

## saving job configuration:
* go to (jenkins_url)/job/<job name\>/config.xml and save the xml

## getting plugin list as xml:
* go to (jenkins_url)/pluginManager/api/xml?depth=1&xpath=/\*/\*/shortName|/\*/\*/version&wrapper=plugins

## resetting job history and it's number
* go to "Manage Jenkins" -> "Script Console"
* copy the lines below and replace the "copy_folder" with the job name
* after that press run.
```
def jobName = "copy_folder"
def job = Jenkins.instance.getItemByFullName(jobName)
job.getBuilds().each { it.delete() }
job.nextBuildNumber = 1
job.save()
```
* previously we used:
```
def job = Jenkins.instance.getItem(jobName)
```

## Back to jenkins menu page
* [Back to jenkins menu page](https://github.com/noobaa/noobaa-core/wiki/jenkins-menu)



