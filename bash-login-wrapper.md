# create bash login wrapper

* mkdir -p /var/lib/jenkins/
* vim /var/lib/jenkins/bash-login-wrapper
* in the file write the following lines:
```
#!/bin/sh
exec /bin/bash -l "$@"
```
* chmod 777 /var/lib/jenkins/bash-login-wrapper