In order to provide Google Cloud VM image, you will need to copy test drive clean image to Google cloud storage
Images list is available in the following [link](https://console.cloud.google.com/compute/images?project=noobaa-test-1)

The command is in the following syntax: 
_gcloud compute images export --destination-uri **<Test drive image>**  --image  **<image name>**_


For example:

gcloud compute images export --destination-uri **https://storage.cloud.google.com/noobaa-releases/2.8.1/NooBaa-2.8.1-GCP-image**     --image  **noobaa-2-8-1-byol**

