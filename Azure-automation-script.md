### Usage

```
node src/deploy/azure.js --help 
```
Shows top level help
To show the usage and exampled of each section of azure.js (server/agent/lg) run the following (in this example, server)
```
node src/deploy/azure.js --help server
```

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

 pass: ```0bj3ctSt0r3!```
