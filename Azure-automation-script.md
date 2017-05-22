### Usage

```
node src/deploy/azure.js \
  --app <server> \
  --resource <resource-group> \
  --storage <storage-account> \
  --vnet <vnet> \
  --scale <agents-number> or --servers <cluster-servers> or --addallimages\
  --agent_conf <agent-conf> \
  --os <os-name> \
  --location <location-name> (optional)
```

- **app** - The ip address or name of the target server, or the name of the newly added server/s - <app>X /
in case of using servers option

- **resource** - The name of the target Azure resource group (containing the server)

- **storage** - The name of the target Azure storage account

- **vnet** - The name of the target Azure virtual network (connected to the server)

- **scale** - works as intended scale 0 will remove all your agents (added by the script of course)
and scale X will add/remove the number of agent to get to X agents in your azure env.

- **servers** - will add one or more noobaa server in azure - if servers are more than 1 - will cluster the servers - the servers name are taken from app. 
**please be advised** - if you are using a storage account which doesn't hold the default servers image - copying the image to this acount may be lengthy (around 10 minutes)

- **addallimages** - will add all of the possible agents listed below under os

- **os** - decide what operating system you want your agent to be from the following options: ubuntu16 / ubuntu14 / ubuntu12 / centos6 / centos7 / rhel6 / rhel7 / win2012 / win2008 / win2016.

- **location** - Optional. Target location. Defaults to 'eastus'

### Requirements

1. Make sure you have this in your .env:

 ```
 AZURE_SUBSCRIPTION_ID=XXXXX
 CLIENT_ID=XXXXX
 APPLICATION_SECRET=XXXXX
 DOMAIN=XXXXX
 AZURE_STORAGE_CONNECTION_STRING='DefaultEndpointsProtocol=https;AccountName=XXXXX;AccountKey=XXXXX'
 ```

 - **AZURE_STORAGE_CONNECTION_STRING.AccountName** is the storage account name being used in the request.

 - **AZURE_STORAGE_CONNECTION_STRING.AccountKey** can be found in the storage resource => Access Keys => key1. 

2. Install azure sdk

 ```
 npm install azure
 ```

### Connection to the agents

 These credentials may be used for ssh into any of the created agents

 username: ```notadmin```

 pass: ```Passw0rd123!```

### version for the servers 
NooBaa 1.4