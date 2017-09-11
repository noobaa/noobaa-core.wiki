## creating a new Windows slave machine
* Create a new Windows server (we are using the jenkins-7-group rg on azure)
* install chrome
* install java
* install open ssl 32 and 64 bit "https://slproweb.com/products/Win32OpenSSL.html"
* Install visual build tools 2015: "http://landinghub.visualstudio.com/visual-cpp-build-tools"
* Install python 2.7 "https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi"
* Install NVM "https://github.com/coreybutler/nvm-windows/releases/download/1.1.5/nvm-setup.zip"
* Make sure that FW ports are open in the Jenkins server:
* * port 44780 for jenkins
* * port 3389 for rdp
* * port 44157 for java

## setup the server as jenkins slave
* Log into the windows and connect to the jenkins via the UI
* In Jenkins go to: Manage Jenkins => Configure Global Security => Enable security => TCP port for JNLP agents Set it to Fixed with port 44780  
* Add a node
* * Go to: Manage Jenkins => Manage Nodes => New Node
* * Add node name
* * choose "Permanent Agent" and press OK
* in the Configure:
* * On "Remote root directory" add "c:\jenkins"
* * Choose "Launch agents via Java Web Start" and save
* Go to: Manage Jenkins => Manage Nodes => \<node name\>
* * Press lunch
* * When it is connecting press on "File => Install as Windows Service"
* * Start, type Services and Select the Services program.
* * Find Jenkins Slave in the list, Double click to open.
* * Select Startup type => Automatic.
* * Go to the Log On tab, change the Log on as to a user of the machine (notadmin)


* [Back to jenking menu page](https://github.com/noobaa/noobaa-core/wiki/jenkins-menu)