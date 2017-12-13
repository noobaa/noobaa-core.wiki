# Intro

IBM Product for data plan management. Its configuration is not clear, and due to time stress, focused on the "certification" for using NooBaa as a cloud gateway account. 

![](https://www.ibm.com/developerworks/community/blogs/storage_redbooks/resource/BLOGS_UPLOADED_IMAGES/Spectrumscalevisoin.PNG)

## VM

https://www-01.ibm.com/marketing/iwm/iwm/web/pick.do?source=swerpzsw-scale42-3&S_TACT=C458019W&lang=en_US

My copy is here, not sure it will work after 30 days. 

https://storage.googleapis.com/spectrum-scale/SpectrumScale_4.2.3.0_TrialVM_NooBaa.ova

## Setup
1. user is root, password is ibm
2. Check the mac address of the nic that is configured for NAT. Find it with ifconfig. 
In my case, it was enp0s3. 
3. replace all occurrences of ens36 with the right interface, using sed.
4. update /etc/resolve.conf and add nameserver 8.8.8.8
5. write noobaa secret key to pass.txt
6. run the following command 

`mmcloudgateway account pre-test --cloud-type CLEVERSAFE --cloud-url http://<noobaa-ip/dns> --username <access key> --pwd-file pass.txt  --server-cert-path <[optional, for ssl] noobaa selfsigned **certificate** from noobaa>`

7. In order to run it with S3 cloud-type, perform the following steps:
* edit /etc/dnsmasq.conf and add the following line
address=/amazonaws.com/<noobaa-ip>
* systemctl restart dnsmasq
* add the following lines to /etc/resolv.conf  
nameserver 127.0.0.1
nameserver 8.8.8.8
* update noobaa .env with S3_VIRTUAL_HOST_SUFFIX=.s3.amazonaws.com
* restart s3rver
* make sure latest version includes the required fixes - s3_get_bucket_acl.js - look for _attr under Grantee. Should include xmlns:xsi 
* run the following command 

`mmcloudgateway account pre-test --cloud-type S3 --username <access key> --pwd-file pass.txt`


