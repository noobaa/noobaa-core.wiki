to remove a member there are 2 steps that we need to perform:
1. remove the member from mongodb replica-set configuration
2. remove the member from our own database and system files. these includes:
   - clsuters collection in mongo 
   - `.env` file

## First step - remove member from mongodb configuration
This step will remove a member from the replica set, and should restore the PRIMARY in case there isn't a majority to elect one (e.g. a cluster of 2 members, and one is down). [The instructions are based on this document](https://docs.mongodb.com/manual/tutorial/remove-replica-set-member/)
- If it's not already down - shut down or stop mongod in the member you want to remove.
- if there is a PRIMARY (master) node, go into the mongo shell in that machine
   - When clusterized, use `mongors` instead of `mongo`. It is a wrapper to the mongo shell which authenticates the mongo shell using the ssl certificates.
   - you still need to specify the port, so the command to run the shell is `mongors --port 27000`
- in the mongo shell you need to get the current replica set configuration using `rs.config()` command. e.g: 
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
- Identify the member you want to remove in the `members` array, and remove it from the configuration. e.g:
```
test:PRIMARY> rs_config.members = [ rs_config.members[0] ] // use only member 0 as a member
```
- Now configure the replica set with the new configuration, using `rs.reconfig` command:
```
test:PRIMARY> rs.reconfig(rs_config)
{ "ok" : 1 }
```
- Now if you run `rs.config()` you should see the new configuration:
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
