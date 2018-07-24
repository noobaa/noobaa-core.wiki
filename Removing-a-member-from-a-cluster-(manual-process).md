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
      - for example if you remove the server in members[1]:  
`rs_config.members = [ rs_config.members[0], rs_config.members[2], ...]`
   - set the edited configuration: `rs.reconfig(rs_config, {force: true})`
3. **Only in the master** - use nbcore and update `clusters` collection with the correct topology:
   - remove the document of the removed server from the clusters collection:  
`db.clusters.remove({ owner_address: removed_server_ip })`
   - for each other documents in the clusters collection - update the servers array under shards[0] to contain only the ips of the servers that are included in the cluster:  
`db.clusters.updateMany({},{$set:{"shards.0.servers":[ { "address" : ip1 }, { "address" : ip2 }, ... ]}})`
4. **In all members of the cluster** - update `MONGO_RS_URL` in .env to exclude the removed ip
5. **In all members cluster** - restart all services other than mongo_wrapper:  
`supervisorctl restart bg_workers hosted_agents s3rver webserver mongo_monitor`

6. **If only one server remains in the cluster**, it should be put back into stand alone mode instead of replica set of one server:
   - restore original supervisor.conf file (first backup the existing one)
   ``` 
   cp /etc/noobaa_supervisor.conf /etc/noobaa_supervisor_replset_backup.conf
   cp /root/node_modules/noobaa-core/src/deploy/NVA_build/noobaa_supervisor.conf /etc/noobaa_supervisor.conf
   rm /tmp/mongo_wrapper_backoff
   remove MONGO_RS_URL from .env
    ```

   - `supervisorctl reload`
   - go into mongo shell `mongo nbcore`
      - remove is_clusterized flag (you should only have one document under clusters, so we are using updateOne):  
`db.clusters.updateOne({},{$set:{"is_clusterized" : false}})`
      - drop the local database which holds replica set configurations, so we can create another replica set later:
         - `use local`
         - `db.dropDatabase()`










