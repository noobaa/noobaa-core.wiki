General ReplicaSet and Sharding deployment. Assumes MongoDB version 3.2 and up.

This page will be broken into 3 sections:

1. [Creating a Replica Set in MongoDB](#my-Creating a Replica Set in MongoDB)
2. [Creating a Shard Cluster in MongoDB](#Creating a Shard Cluster in MongoDB)
3. [Creating a Shard Cluster with Replica Set for Each Shard in Mongodb](#Creating a Shard Cluster with Replica Set for Each Shard in Mongodb)

#### Creating a Replica Set in MongoDB

**MongoDB Documentation**
* [Deploying a new replica set](https://docs.mongodb.org/manual/tutorial/deploy-replica-set/)
* [Converting an existing stand-alone mongo to a replica set](https://docs.mongodb.org/manual/tutorial/convert-standalone-to-replica-set/)
* [Considerations for a Geo distributed replica set](https://docs.mongodb.org/manual/tutorial/deploy-geographically-distributed-replica-set/)

**Cut to the Chase**

1. Have three machines installed with the same version of MongoDB.
2. On each of the machine start the mongod service with the --replSet "_NAME_OF_REPLICA_"
   (in our case, update the /etc/noobaa_supervisor.conf command for the mongodb service)
3. 
4.

#### Creating a Shard Cluster in MongoDB

#### Creating a Shard Cluster with Replica Set for Each Shard in Mongodb