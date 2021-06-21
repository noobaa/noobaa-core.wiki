NSFS (short for Namespace-Filesystem) is a capability to use a shared filesystem (mounted in the endpoints) for the storage of S3 buckets, while keeping a 1-1 mapping between Object and File.

## Step 1 - Deploy in Kubernetes

This feature is currently (2021-Apr-22) under development, and it is recommended to use latest weekly master releases, starting from the build tagged with `master-20210419`.

Refer to this guide:
https://github.com/noobaa/noobaa-core/wiki/Weekly-Master-Builds


## Step 2 - Create PVC

For NSFS to work it requires a PVC for the filesystem, with a ReadWriteMany accessMode so that we can scale the endpoints to any node in the cluster and still be able to share the volume.

Ideally this PVC will be allocated by a provisioner, such as the CSI provisioner of rook-ceph.cephfs.csi.ceph.com ([link](https://rook.io/docs/rook/v1.6/ceph-filesystem.html)).

If you don't have a CSI provisioner you can just set up a local volume manually using this guide:
https://github.com/noobaa/noobaa-core/wiki/NSFS-using-a-Local-PV-on-k8s


## Step 3 - Access Permissions

S3 access will be determined by the mapping of each S3 account to UID/GID (see Step 6 - Create Account) and the access of that UID/GID to the dirs and files in the filesystem.
The filesystem admin should set up the ACLs/unix-permissions for the mounted FS path to the needed UIDs/GIDs that would be used to access it.

For dev/test the simplest way to set this up is to give full access to all:
```
mkdir -p /nsfs/bucket-path
chmod -R 777 /nsfs/bucket-path
```
where 'bucket-path' is a path will be provided while bucket creating (step 6) for export flow 


> #### MINIKUBE
>
> Connect to minikube node and create required folders
>
> ```   
>    minikube ssh
>    sudo mkdir -p /nsfs/bucket-path
>    sudo chmod -R 777 /nsfs/bucket-path
> ```

## Step 4 - Create NSFS Resource

A namespace resource is a configuration entity that represents the mounted filesystem in the noobaa system.

You need to provide it with some information:
- name - choose how to name it, perhaps follow the same name as the PVC or the Filesystem. You will use this name later when creating buckets that use this filesystem.
- pvc-name - the name of the pvc in which the filesystem resides.
- fs_backend (optional) - When empty will assume basic POSIX filesystem only. Supported backend types: `NFSv4`, `CEPH_FS`, `GPFS`. Setting the more specific backend will allow optimization based on the capabilities of the underlying filesystem.

Here is an example of calling this API:

``` noobaa namespacestore create nsfs my-ns-store --pvc-name='nsfs-vol' --fs-backend='GPFS'```

It will create a mounted file system /nsfs/my-ns-store on endpoint pod which points to /nsfs created in step 3.

To verify it, connect to endpoint pod:
```
ls /nsfs/my-ns-store
   bucket-path
```

## Step 5 - Create Account(s)

Create accounts with NSFS configuration:
- Map the account to a UID/GID
- Set up the directory for new buckets created from S3 for this account (TBD)
- Note that allowed_buckets should be set to full_permission because the filesystem permissions of the UID will be used to resolve the allowed buckets for this account.


```
noobaa api account_api create_account '{
  "email": "jenia@noobaa.io",
  "name" : "jenia",
  "has_login": false,
  "s3_access": true,
  "allowed_buckets": { "full_permission": true },
  "default_resource": "my-ns-store", // needed for buckets creation using s3
  "nsfs_account_config": {
    "uid": *INSERT_UID*,
    "gid": *INSERT_GID*,
    "new_buckets_path": "/", // the path in which new buckets created via s3 will be placed
  }
}'
```

Create account returns a response with S3 credentials:
```
INFO[0001] ✅ RPC: account.create_account() Response OK: took 205.7ms 
access_keys:
- access_key: *NOOBAA_ACCOUNT_ACCESS_KEY*
  secret_key: *NOOBAA_ACCOUNT_SECRET_KEY*
```

You can also perform a list accounts command in order to see the configured NSFS accounts (besides all other accounts of the system)
```
noobaa api account_api list_accounts {}
```

If you are interested in a particular account you can read it's information directly by email:
```
noobaa api account_api read_account '{"email":"jenia@noobaa.io"}'
```


## Step 6 - Create Bucket(s) - via noobaa API

NSFS Buckets are like creating an "export" for a filesystem directory in the S3 service.

The following API call will create a bucket with the specified name, and redirect it to a specified path from the NSFS resource that was created in Step 5 - Create NSFS Resource.

```
noobaa api bucket_api create_bucket '{
  "name": "my-ns-bucket",
  "namespace":{
    "write_resource": { "resource": "my-ns-store", "path": "bucket-path/" },
    "read_resources": [ { "resource": "my-ns-store", "path": "bucket-path/" }]
  }
}'
```


## Step 7 - Connect S3 Client

Configure the S3 client application and access the FS via S3 from the endpoint

Application S3 config:
```
AWS_ACCESS_KEY_ID=*NOOBAA_ACCOUNT_ACCESS_KEY*
AWS_SECRET_ACCESS_KEY=*NOOBAA_ACCOUNT_SECRET_KEY*
S3_ENDPOINT=s3.noobaa.svc (or nodePort address from noobaa status)
BUCKET_NAME=fs1-jenia-bucket
```
> #### For aws cli client
> ```
> $ aws configure
> AWS Access Key ID []: *NOOBAA_ACCOUNT_ACCESS_KEY*
> AWS Secret Access Key []: *NOOBAA_ACCOUNT_SECRET_KEY*
> Default region name [None]:
> Default output format [None]:
> ```



## Step 8 - Create Bucket(s)
##### ***VIA S3***

Use the S3 client configured in step 8 to create new buckets under the new_buckets_path in the default_resource configured by the requesting account

for instance, use the s3 CLI tool:
```
# s3 mb s3://test
```

a new filesystem directory called test will be created by noobaa.

## Step 9 - Put entity to Bucket(s)
##### ***VIA AWS cli client***

> aws s3api --endpoint-url ***\<S3 NodePorts\>*** --no-verify-ssl put-object --bucket **my-ns-bucket** --key ***\<destination file name\>*** --body ***\<source file\>***