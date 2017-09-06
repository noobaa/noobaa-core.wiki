In any step of the process, if for some reason you don't see `mongod` running or can't using the shell, try to do the following:
- if exists, delete file `/tmp/mongo_wrapper_backoff`
- edit /etc/noobaa_supervisor.conf and remove `--testsystem` flag from mongo_wrapper program. after editing run `supervisorctl update`
- if it still doesn't work try to see if for some reason mongo_wrapper is running outside of supervisor (has parent pid of 1) in that case try:
   - `supervisorctl shutdown`
   - kill all mongo_wrapper and mongod processes
   - `supervisord`

# Step by step process
1. **In the removed member (if alive)** - `supervisorctl stop all`
2. **Only in the master** - reconfigure the replica set to exclude the removed member:
   - run mongo shell: `mongors --port 27000`
   - store the configuration in a local variable: `var rs_config = rs.config()`
   - edit `rs_config.members` variable to exclude the removed node
      - for example if you exclude members[1]:  
`rs_config.members = [ rs_config.members[0], rs_config.members[2], ...]`
   - set the edited configuration: `rs.reconfig(rs_config, {force: true})`
3. **Only in the master** - update `clusters` collection with the correct topology:
   - remove the document of the removed server from the clusters collection:  
`db.clusters.remove({ owner_address: removed_server_ip })`
   - for each other documents in the clusters collection - update the servers array under shards[0] to contain only the ips of the servers that are included in the cluster:  
`db.clusters.updateMany({},{$set:{"shards.0.servers":[ { "address" : ip1 }, { "address" : ip2 }, ... ]}})`
4. **In all members of the cluster** - update `MONGO_RS_URL` in .env to exclude the removed ip
5. **In all members cluster** - restart all services other than mongo_wrapper:  
`supervisorctl restart bg_workers hosted_agents s3rver webserver mongo_monitor`

6. If only one server remains in the cluster, it should be put back into stand alone mode instead of replica set of one server:
   - restore original supervisor.conf file (first backup the existing one)
      - `cp /etc/noobaa_supervisor.conf /etc/noobaa_supervisor_replset_backup.conf`
      - `cp /root/node_modules/noobaa-core/src/deploy/NVA_build/noobaa_supervisor.conf /etc/noobaa_supervisor.conf`
   - `supervisorctl reload`
   - go into mongo shell `mongo nbcore`
      - remove is_clusterized flag (you should only have one document under clusters, so we are using updateOne):  
`db.clusters.updateOne({},{$set:{"is_clusterized" : false}})`
      - drop the local database which holds replica set configurations, so we can create another replica set later:
         - `use local`
         - `db.dropDatabase()`






# More detailed explanation 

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











