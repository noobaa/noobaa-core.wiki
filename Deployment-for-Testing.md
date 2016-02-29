There are two scripts, one for amazon (src/deploy/ec2_deploy_agents.js) and one for google (src/deploy/gcloud.js).

Both get the same parameters. You must have settings in your .env

AWS_ACCESS_KEY_ID=

AWS_SECRET_ACCESS_KEY=

AWS_REGION=eu-central-1

GOOGLE_SERVICE_ACCOUNT_EMAIL=

GOOGLE_SERVICE_ACCOUNT_KEY_FILE=

GOOGLE_PROJECT_NAME=


If multi docker hosts are needed a router is needed. instructions below

**Deployment examples:**

Example of 30 dockers hosts, 150 dockers on each. 

Setting up a router (one per setup):

`node src/deploy/gcloud --set_router --region europe-west1-b --app <Metadata_Server_IP> --agent_conf <copy_config_string_from_ui>`

Running dockers that use this router 

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region europe-west1-b --dockers 150 --scale 30 ` 

Additional examples:

`node src/deploy/ec2_deploy_agents.js --agent_conf <copy_config_string_from_ui> --scale 100 --dockers 100 --app <Metadata_Server_IP>  --region 'eu-central-1' --router <router_ip_that_we_set_with_set_router>`

it will start a total of 10000 dockers on 100 machines, all points to Metadata_Server_IP and start on eu-central-1 region only

`node src/deploy/ec2_deploy_agents.js --agent_conf <copy_config_string_from_ui> --scale 100 --dockers 50 --app <Metadata_Server_IP> --router <router_ip_that_we_set_with_set_router>`

Will start a total of 5000 dockers on 100 machines spread on all amazon regions. 


`node src/deploy/ec2_deploy_agents.js --agent_conf <copy_config_string_from_ui> --scale 100 --win --app <Metadata_Server_IP> `

Will start a total of 100 windows machines on 100 machines spread on all amazon regions. 


**19K nodes setup:**

Setting up a router (one per setup):

`node src/deploy/gcloud --set_router --region europe-west1-b --app <Metadata_Server_IP> --agent_conf <copy_config_string_from_ui>`

Running dockers that use this router 

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region europe-west1-b --dockers 150 --scale 60 ` 

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region us-central1-f --dockers 150 --scale 60 ` 

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region us-east-1 --dockers 150 --scale 10 ` 


Shutting down:

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region europe-west1-b --dockers 150 --scale 0 --term ` 

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region us-central1-f --dockers 150 --scale 0 --term ` 

`node src/deploy/gcloud.js  --agent_conf <copy_config_string_from_ui>  --router <router_ip_that_we_set_with_set_router>  --app  <Metadata_Server_IP> --region us-east-1 --dockers 150 --scale 0 --term ` 





**multiple servers command:**

`pssh -h servers.txt -x"-oStrictHostKeyChecking=no -i noobaa-demo.pem" -l ubuntu  "ls"`
