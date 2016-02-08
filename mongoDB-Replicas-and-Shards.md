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
2. On each of the machine start the mongod service with the _--replSet "_NAME_OF_REPLICA_"_
   (in our case, update the /etc/noobaa_supervisor.conf command for the mongodb service)
3. On one of the nodes (the one you wish to be the primary) run_ rs.initiate()_
4. On the primary node, run _rs.add(IP:PORT)_ for each additional node in the replica set
5. You can verify the replica set configuration and status by using _rs.status()_ and _rs.conf()_

These steps can also be performed via the mongo config file.

#### Creating a Shard Cluster in MongoDB

#### Creating a Shard Cluster with Replica Set for Each Shard in Mongodb