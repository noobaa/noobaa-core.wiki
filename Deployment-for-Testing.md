**Deployment examples:**

`node src/deploy/ec2.js --scale 100 --dockers 100 --app noobaa-alpha.herokuapp.com  --region 'eu-central-1' `

it will start a total of 10000 dockers on 100 machines, all points to noobaa-alpha.herokuapp.com and start on eu-central-1 region only

`node src/deploy/ec2.js --scale 100 --dockers 50 --app noobaa-alpha.herokuapp.com `

Will start a total of 5000 dockers on 100 machines spread on all amazon regions. 

`node src/deploy/ec2.js --scale 50 --dockers 100 --app noobaa-alpha.herokuapp.com `

Will start a total of 5000 dockers on 50 machines spread on all amazon regions. 

`node src/deploy/ec2.js --scale 100 --win --app noobaa-alpha.herokuapp.com `

Will start a total of 100 windows machines on 100 machines spread on all amazon regions. 


**multiple servers command:**

`pssh -h servers.txt -x"-oStrictHostKeyChecking=no -i noobaa-demo.pem" -l ubuntu  "ls"`
