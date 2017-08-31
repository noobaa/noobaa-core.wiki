# performance testing

# • Network:
  * [linux: iperf](https://github.com/noobaa/noobaa-core/wiki/Iperf)
  * node: src/rpc/rpc_benchmark.js
  * node: src/tools/tcp_speed.js
  * node: src/tools/http_speed.js

# • Drive:
  * [linux: iozone](https://github.com/noobaa/noobaa-core/wiki/iozone)
  * node: src/agent/block_store_speed.js
  * node: missing another tool to test direct FS write/read performance

# • CPU:
  * node: src/rpc/coding_speed.js
  * node: src/rpc/cpu_speed.js
  * node: src/rpc/rand_speed.js

# • Base line:
  * [Base line](https://github.com/noobaa/noobaa-core/wiki/Base-line)