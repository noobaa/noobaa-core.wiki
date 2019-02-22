# RPC

NooBaa RPC is basically a simple JSON-in-JSON-out API.

## API Schema
The API's are defined as JSON-schema which are located in the project under `src/api/`.

## Transports
NooBaa RPC supports multiple transports for different internal use cases (tcp, ws, http, udp), but the easiest one to use as a person is HTTP with CURL.

## CURL Examples:

(Note: I'm using `jq` to pretty print json. Install it on Mac with `brew install jq`)

### Create System
```
$ curl http://127.0.0.1:5001/rpc/ -sd '{"api":"system_api","method":"create_system","auth_token":"","params":{ "name":"demo", "email":"demo@noobaa.com", "password":"*****", "activation_code":"123" }}' | jq

{
  "op": "res",
  "reqid": null,
  "took": 2017.9986989996396,
  "reply": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2NvdW50X2lkIjoiNWM2ZmFjZjcxYjBlN2U1YmE1Mjg0MjgxIiwic3lzdGVtX2lkIjoiNWM2ZmFjZjcxYjBlN2U1YmE1Mjg0MjgyIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNTUwODIyNjQ3fQ.v0Yg-6H4nokGCQAeKVmSXnSSMs8PV9ciwUGR--LOe2s"
  }
}
```

You can use the token inline, but it would be easier to save it to a file:
```
echo "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2NvdW50X2lkIjoiNWM2ZmFjZjcxYjBlN2U1YmE1Mjg0MjgxIiwic3lzdGVtX2lkIjoiNWM2ZmFjZjcxYjBlN2U1YmE1Mjg0MjgyIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNTUwODIyNjQ3fQ.v0Yg-6H4nokGCQAeKVmSXnSSMs8PV9ciwUGR--LOe2s" > .nbtoken
```

### Read Auth / System (no params, just auth_token)
Pass the auth token (JWT token) to authenticate to the API:

```
$ curl http://127.0.0.1:5001/rpc/ -sd '{
  "api": "auth_api",
  "method": "read_auth",
  "auth_token": "'$(cat .nbtoken)'"
}' | jq

{
  "op": "res",
  "reqid": null,
  "took": 0.8202969999983907,
  "reply": {
    "role": "admin",
    "account": {
      "name": "demo",
      "email": "demo@noobaa.com"
    },
    "system": {
      "name": "demo"
    }
  }
}

$ curl http://127.0.0.1:5001/rpc/ -sd '{
  "api": "system_api",
  "method": "read_system",
  "auth_token": "'$(cat .nbtoken)'"
}' | jq

{
  "op": "res",
  "reqid": null,
  "took": 47.75764900026843,
  "reply": {
    "name": "demo",
    ...
    ...
  }
}
```

### Get node installation string (example with params)
```
$ curl http://127.0.0.1:5001/rpc/ -sd '{
  "api": "system_api",
  "method": "get_node_installation_string",
  "params": { "exclude_drives": ["C:"] },
  "auth_token": "'$(cat .nbtoken)'"
}' | jq

{
  "op": "res",
  "reqid": null,
  "took": 58.89307500002906,
  "reply": {
    "LINUX": "wget ...",
    "WINDOWS": "Import-Module BitsTransfer ; Start-BitsTransfer ...",
    "KUBERNETES": "apiVersion: apps/v1beta1\nkind: StatefulSet\nmetadata:\n  name: noobaa-agent\n ..."
  }
}
```


