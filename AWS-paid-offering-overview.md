AWS paid offer requires that we will not ask the customer to get his activation code.

**The current temporary solution is the following:**

1. Cloud-init script will register the instance and use `<instance id>@noobaa.com`
2. The registration will update temporary storage on zapier https://store.zapier.com/api/records?secret= `<instance id>@noobaa.com`
3. The setup web console window will show the username (`<instance id>@noobaa.com`) and [optionaly] the activation code, instead of asking for the customer input.
4. The activation process will clean up the temporary storage from zapier. 

**AWS metadata contains all the required information**

 http://169.254.169.254/latest/dynamic/instance-identity/document
The response is the following JSON. This is also the way to figure if we need this process or not (if we can't get the marketplaceProductCodes, we should behave normally)

`{`
  `“devpayProductCodes” : null,`
    `“marketplaceProductCodes” : [ “1etpchki9tt3cug6esogoyq1k” ],`
  `“availabilityZone” : “us-east-1a”,`
  `“version” : “2017-09-30”,`
  `“instanceId” : “i-0490eb289e26e0210”,`
  `“billingProducts” : null,`
  `“instanceType” : “t2.large”,`
  `“pendingTime” : “2017-11-21T19:49:15Z”,`
  `“privateIp” : “172.30.0.18",`
  `“accountId” : “638243541865",`
  `“architecture” : “x86_64",`
  `“kernelId” : null,`
  `“ramdiskId” : null,`
  `“imageId” : “ami-ba66eec0",`
  `“region” : “us-east-1"`
`}`

**Zaps used for this process are:**

1. https://zapier.com/app/editor/29300523/overview - store aws activation in temporary storage (triggered by hubspot update of the activation code. Will happen only for instance@noobaa.com pattern)
2. https://zapier.com/app/editor/29300701/overview - delete aws activation code from temporary storage (triggered by hubspot update of the activated. Will happen only for instance@noobaa.com pattern)


Known issue - not the most secure solution, but good enough for now. 
