In order to provide Google Cloud VM image, you will need to copy test drive clean image to Google cloud storage
Images list is available in the following [link](https://console.cloud.google.com/compute/images?project=noobaa-test-1)

The command is in the following syntax: 
_gcloud compute images export --destination-uri **<Test drive image>**  --image  **<image name>**_


For example:

gcloud compute images export --destination-uri **https://storage.cloud.google.com/noobaa-releases/2.8.1/NooBaa-2.8.1-GCP-image.tar.gz**     --image  **noobaa-2-8-1-byol**

The customer should follow the instructions on this [page](https://cloud.google.com/compute/docs/images/import-existing-image), jump to _**After you upload the image to Google Cloud Storage, import the image file to your custom images list.**_
The steps are:
* In the GCP Console, go to the Images page.
* At the top of the page, click Create image.
* In the Name field, specify a unique name for the image.
* Optionally, specify an image family for your new image, or configure specific encryption settings for the image.
* Click the Source menu and select Cloud Storage file.
* Enter the path to the compressed-image.tar.gz file that you uploaded to Cloud Storage.
 [BUCKET_NAME]/compressed-image.tar.gz
* Click the Create button to import the image. The process can take several minutes depending on the size of the boot disk image.

