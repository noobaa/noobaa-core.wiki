## Using `pg_stat_statements` to get the top CPU\time consuming queries 

* connect to the DB pod and run `psql`
   ```
   oc rsh noobaa-db-pg-0
   # inside the DB pod use psql
   psql -d nbcore
   ```
* load the `pg_stat_statements` extension
   ```
   create extension pg_stat_statements;
   ```
* reset the pg_stat_statement counters
   ```
   select pg_stat_reset();
   select pg_stat_statements_reset();
   ```
* wait for a few minutes to collect stats
* use the `pg_stat_statements` table to get stats. e.g.:
   ```sql
   select * from pg_stat_statements order by total_time desc limit 20;
   ```
* a nicer query to get information in a cleaner way:
   ```sql
   SELECT substring(query, 1, 100) AS short_query,
              round(total_time::numeric, 2) AS total_time,
              calls,
              round(mean_time::numeric, 2) AS mean,
              round((100 * total_time /
              sum(total_time::numeric) OVER ())::numeric, 2) AS percentage_cpu
   FROM    pg_stat_statements
   ORDER BY total_time DESC
   LIMIT 20;
   ```


## Enabling query logging in core\endpoints logs 
* add the env `PG_ENABLE_QUERY_LOG='true'` to `noobaa-core` statefulet or `noobaa-endpoint` deployment
* after the pods restart, each DB query is logged in the pods logs, with the label `QUERY_LOG`. e.g.:
   ```
   Jul-14 10:18:21.012 [WebServer/41]    [L0] core.util.postgres_client:: QUERY_LOG: {
       "tag": "T00000000|Q00000395",
       "took": "6.0ms",
       "query": { "text": "SELECT * FROM endpointgroupreports WHERE (data->>'group_name'='598aea64-e9c8-4771-9d94-c263f508f644' and data->'start_time'>='1657792800000'::jsonb and data->'end_time'<='1657793400000'::jsonb)" },
       "clients_pool": { "total": 10, "waiting": 0, "idle": 6 },
       "stack": ["    at log_query (/root/node_modules/noobaa-core/src/util/postgres_client.js:179:17)", "    at _do_query (/root/node_modules/noobaa-core/src/util/postgres_client.js:238:19)", "    at runMicrotasks (<anonymous>)", "    at processTicksAndRejections (internal/process/task_queues.js:95:5)", "    at async PostgresTable.find (/root/node_modules/noobaa-core/src/util/postgres_client.js:767:25)", "    at async _get_endpoint_groups (/root/node_modules/noobaa-core/src/server/system_services/system_server.js:1262:21)", "    at async /root/node_modules/noobaa-core/src/util/promise.js:103:46", "    at async Promise.all (index 8)", "    at async Object.map_props (/root/node_modules/noobaa-core/src/util/promise.js:101:9)", "    at async Object.read_system (/root/node_modules/noobaa-core/src/server/system_services/system_server.js:481:9)"]
   }
   ```