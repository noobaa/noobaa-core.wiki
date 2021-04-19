This is a WIP feature. 

## Step 1
Download images I’ve built and pushed to docker hub -
```
docker pull jeniawhite/noobaa-core:nsfs 
docker pull jeniawhite/noobaa-operator:nsfs
```
Download the cli I've build from S3 -
```
curl URL > noobaa
```
Use the cli to install to the noobaa namespace:
```
noobaa install -n noobaa --operator-image='jeniawhite/noobaa-operator:nsfs' --noobaa-image='jeniawhite/noobaa-core:nsfs'
```
I also suggest to update the current namespace to noobaa so you don’t need to add “-n noobaa” to all kubectl / noobaa commands:
```
kubectl config set-context --current --namespace noobaa
```

## Step 2

Assuming the filesystem to expose is mounted in /nsfs in the node.

We will create a local PV that represents the mounted file system on the node at /nsfs.

Download and create the yamls attached below -
```
kubectl create -f nsfs-local-class.yaml
kubectl create -f nsfs-local-pv.yaml
kubectl create -f nsfs-local-pvc.yaml
```

nsfs-local-class.yaml:
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nsfs-local
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

nsfs-local-pv.yaml:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nsfs-vol
spec:
  storageClassName: nsfs-local
  volumeMode: Filesystem
  persistentVolumeReclaimPolicy: Retain
  local:
    path: /nsfs/
  capacity:
    storage: 1Ti
  accessModes:
    - ReadWriteMany
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/os
              operator: Exists
```

nsfs-local-pvc.yaml:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nsfs-vol
spec:
  storageClassName: nsfs-local
  resources:
    requests:
      storage: 1Ti
  accessModes:
    - ReadWriteMany
```

## Step 3

Update the noobaa endpoints deployment to mount the volume -

```
kubectl patch deployment noobaa-endpoint --patch '{
  "spec": { "template": { "spec": {
    "volumes": [{
      "name": "nsfs",
      "persistentVolumeClaim": {"claimName": "nsfs-vol"}
    }],
    "containers": [{
      "name": "endpoint",
      "volumeMounts": [{ "name": "nsfs", "mountPath": "/nsfs" }]
    }]
  }}}
}'
```

## Step 4 

Apply the security context of the endpoint deployment
```
kubectl edit deployment noobaa-endpoint
```
Remove the empty securityContext property from the YAML
Add the following securityContext in path `Deployment.spec.template.spec.containers[0].securityContext` of the YAML:
```
securityContext:
  capabilities:
    add:
    - SETUID
    - SETGID
```

## Step 5

Create an fs account:

```
noobaa api account_api create_account '{
  "email": "jenia@noobaa.io",
  "name" : "jenia",
  "has_login": false,
    "s3_access": true,
    "allowed_buckets": {
        "full_permission": true
    },
  "nsfs_account_config": {
   "uid": *INSERT_UID*,
   "gid": *INSERT_GID*
  }
}'
```

This should give out a response with the credentials to use
```
INFO[0001] ✅ RPC: account.create_account() Response OK: took 205.7ms 
access_keys:
- access_key: *NOOBAA_ACCOUNT_ACCESS_KEY*
  secret_key: *NOOBAA_ACCOUNT_SECRET_KEY*
token: *TOKEN*
```

Create a namespace resource:

```
noobaa api pool_api create_namespace_resource '{
  "name": "nsr", 
  "nsfs_config": {
      "fs_backend": "GPFS",   
      "fs_root_path": "/nsfs/nsfs"           
  }
}'
```

Create namespace bucket:

```
noobaa api bucket_api create_bucket '{
  "name": "nsfs",
  "namespace":{
    "write_resource": { "resource": "nsr" },
    "read_resources": [ { "resource": "nsr" }]
  }
}'
```

Application S3 config:
```
AWS_ACCESS_KEY_ID=$NOOBAA_ACCOUNT_ACCESS_KEY
AWS_SECRET_ACCESS_KEY=$NOOBAA_ACCOUNT_SECRET_KEY
S3_ENDPOINT=s3.noobaa.svc (or nodePort address from noobaa status)
BUCKET_NAME=nsfs
```

We might need to create the bucket folder manually on the mount point:
```
mkdir -p /nsfs/nsfs
chmod -R 777 /nsfs
```




