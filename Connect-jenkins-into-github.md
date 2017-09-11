# Connect jenkins into github

## Create a jenkins credentials
* Go to Credentials => System => "Add domain" 
* On the "Domain Name" type "github.com"
* In "Specification" click on add and choose "Hostname"
* Under include type "github.com"
* Click OK
* Choose the Domain and press on "Add Credentials"
* On "Kind" choose "SSH Username With Private Key"
* On "Username" Type a descriptive username: "Jenkins Github SSH"
* On "Private Key" choose: " From the Jenkins master ~/.ssh "
* Press "OK"

## Setup ssh key on jenkins server (master)
* SSh to the Jenkins server
* sudo -i
* Run bash as jenkins user "sudo -H -u jenkins bash"
* Generate SSH key "ssh-keygen -t rsa -b 4096" (accept all default suggestions).
* Get the public SSH key "cat /var/lib/jenkins/.ssh/id_rsa.pub"
* Ask the github repository owner to add the generated key to the repository "deploy keys"
* Check that the SSH key is set on the jenkins by running: "ssh -T git@github.com" (you should expect seeing: You've successfully authenticated, but GitHub does not provide shell access.)

