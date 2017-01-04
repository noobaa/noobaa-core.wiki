### Usage

```
node src/deploy/azure.js \
  --app <server> \
  --resource <resource-group> \
  --storage <storage-account> \
  --vnet <vnet> \
  --scale <agents-number> \
  --agent_conf <agent-conf> \
  --os <os-name> \
  --location <location-name> (optional)
```

- **app** - The ip address of the target server

- **resource** - The name of the target Azure resource group (containing the server)

- **storage** - The name of the target Azure storage account

- **vnet** - The name of the target Azure virtual network (connected to the server)

- **scale** - works as intended scale 0 will remove all your agents (added by the script of course)
and scale X will add/remove the number of agent to get to X agents in your azure env.

- **os** - decide what operating system you want your agent to be from the following options: ubuntu16 / ubuntu14 / centos6 / win2012R2 / win2008R2 / win2016.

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