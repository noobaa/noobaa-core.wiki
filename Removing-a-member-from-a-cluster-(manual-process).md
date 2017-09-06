# TL;DR
1. if there is only one single server, edit /etc/noobaa_supervisor.conf and remove "--testsystem" 
2. **In the removed member (if alive)** - `supervisorctl stop all`
3. **In the master** - reconfigure the replica set to exclude the removed member:
   - `mongors --port 27000`
   - `var rs_config = rs.config()`
   - edit `rs_config.members` to exclude the removed node
   - `rs.reconfig(rs_config, {force: true})`
3. **In the master** - update `clusters` collection with the correct topology:
   - `db.clusters.remove({ owner_address: removed_server_ip })`
   - `db.clusters.updateMany({},{$set:{"shards.0.servers": new_servers_array}})`
4. **In all members** - update `MONGO_RS_URL` in .env to exclude the removed ip
5. **In all members** - `supervisorctl restart bg_workers hosted_agents s3rver webserver`


# Long explanation 

## remove member from mongodb configuration
This step will remove a member from the replica set, and should restore the PRIMARY in case there isn't a majority to elect one (e.g. a cluster of 2 members, and one is down). [The instructions are based on this document](https://docs.mongodb.com/manual/tutorial/remove-replica-set-member/)
1. If it's not already down - shut down or stop mongod in the member you want to remove.
2. if there is a PRIMARY (master) node, go into the mongo shell in that machine
   - When clusterized, use `mongors` instead of `mongo`. It is a wrapper to the mongo shell which authenticates the mongo shell using the ssl certificates.
   - you still need to specify the port, so the command to run the shell is `mongors --port 27000`
3. in the mongo shell you need to get the current replica set configuration using `rs.config()` command. e.g: 
```
test:PRIMARY> var rs_config = rs.config()

test:PRIMARY> rs_config
{
	"_id" : "test",
	"version" : 45696,
	"protocolVersion" : NumberLong(1),
	"members" : [
		{
			"_id" : 0,
			"host" : "52.183.37.198:27000",
			"arbiterOnly" : false,
			"buildIndexes" : true,
			"hidden" : false,
			"priority" : 1,
			"tags" : {

			},
			"slaveDelay" : NumberLong(0),
			"votes" : 1
		},
		{
			"_id" : 1,
			"host" : "52.183.38.4:27000",
			"arbiterOnly" : false,
			"buildIndexes" : true,
			"hidden" : false,
			"priority" : 1,
			"tags" : {

			},
			"slaveDelay" : NumberLong(0),
			"votes" : 1
		}
	],
	"settings" : {
		"chainingAllowed" : true,
		"heartbeatIntervalMillis" : 2000,
		"heartbeatTimeoutSecs" : 10,
		"electionTimeoutMillis" : 10000,
		"catchUpTimeoutMillis" : 2000,
		"getLastErrorModes" : {

		},
		"getLastErrorDefaults" : {
			"w" : 1,
			"wtimeout" : 0
		},
		"replicaSetId" : ObjectId("59ae5450bdb5d37058a24f60")
	}
}

```
4. Identify the member you want to remove in the `members` array, and remove it from the configuration. e.g:
```
test:PRIMARY> rs_config.members = [ rs_config.members[0] ] // use only member 0 as a member
```
5. Now configure the replica set with the new configuration, using `rs.reconfig` command. If there is no PRIMARY in the cluster you will need to run from a SECONDARY node using the `force` option:
```
test:PRIMARY> rs.reconfig(rs_config, {force: true})
{ "ok" : 1 }
```
6. Now if you run `rs.config()` you should see the new configuration:
```
test:PRIMARY> rs.config()
{
	"_id" : "test",
	"version" : 45697,
	"protocolVersion" : NumberLong(1),
	"members" : [
		{
			"_id" : 0,
			"host" : "52.183.37.198:27000",
			"arbiterOnly" : false,
			"buildIndexes" : true,
			"hidden" : false,
			"priority" : 1,
			"tags" : {

			},
			"slaveDelay" : NumberLong(0),
			"votes" : 1
		}
	],
	"settings" : {
		"chainingAllowed" : true,
		"heartbeatIntervalMillis" : 2000,
		"heartbeatTimeoutSecs" : 10,
		"electionTimeoutMillis" : 10000,
		"catchUpTimeoutMillis" : 2000,
		"getLastErrorModes" : {

		},
		"getLastErrorDefaults" : {
			"w" : 1,
			"wtimeout" : 0
		},
		"replicaSetId" : ObjectId("59ae5450bdb5d37058a24f60")
	}
}
```

## Update database and system files
1. First update the changes in the `clusters` collection. **From the primary node**, go to the mongo shell (`mongors nbcore --port 27000`).
   - identify the document of the removed node, and remove it from the collection. You can identify the document according to the `owner_address` or the `owner_secret` fields.
   - in the rest of the documents, update the `shards.servers` field with an updated array without the removed server.
2. Now, **In all members of the cluster**, remove the ip of the removed server from `MONGO_RS_URL` in .env
3. **In all members of the cluster** restart all services but mongo `supervisorctl restart bg_workers hosted_agents s3rver webserver`











