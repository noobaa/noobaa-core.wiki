Introduction

NooBaa has an offering for Microsoft Azure Marketplace. 

The offering is a NooBaa core VM ready for deployment. 

In order to upgrade this offering with a newer version, the following steps are required:

1. boot the machine (virtual machines (classic) [noobaa05clean26oct16v2](https://portal.azure.com/#resource/subscriptions/38d88974-5f0b-4ece-84e3-5fb6628393ec/resourceGroups/images/providers/Microsoft.ClassicCompute/virtualMachines/noobaa05clean26oct16v2/overview))
2. Activate, upgrade to the right version
3. login via ssh (noobaaroot and the master secret)
4. run /root/node_modules/noobaa-core/src/deploy/NVA_build/deploy_base/clean_ova.sh azure
5. exit ssh
6. stop the machine
7. click on capture (export the machine)
8. capture result can be found under https://noobaaimages.blob.core.windows.net/images
9. Login to GBIO win machine and open Azure Storage explorer.
10. Navigate to Images container and select the capture (it has the name of the captured machine + suffix)
11. Select the entry and click on the Security icon.
12. Click on the Share Access Signatures, adjust the date to start a week ago and end in three months and click on Generate Signature. For example 
http://noobaaimages.blob.core.windows.net/images/noobaa052clean19oct16v1-os-2016-10-19-4E66CE34.vhd?sv=2014-02-14&sr=c&sig=dJpq0Sra%2FgTvdXVzcQVFMW753Qyjl2yc6Sh23Evse0A%3D&st=2016-10-16T21%3A00%3A00Z&se=2017-03-01T22%3A00%3A00Z&sp=rl
13. Login to https://publish.windowsazure.com/ select our offer and click on VM image. 
14. Add new version and paste the link from point number 12 and click on save
15. Update the document if needed and update the link (under marketing -> links)