### How to enable Erasure Coding for a Bucket

Login to the NooBaa web console and open Developer Tools (`Cmd-Alt-j` on Mac Chrome):

To check the EC state of a bucket (replace with your bucket name):
```javascript
nb.api.bucket.read_bucket({ name:'first.bucket' })
    .then(res => nb.api.tier.read_tier({ name: res.tiering.tiers[0].tier }))
    .then(res => console.warn(res.chunk_coder_config))
```

Update to use EC:
```javascript
nb.api.bucket.read_bucket({ name:'first.bucket' })
    .then(res => nb.api.tier.update_tier({
        name: res.tiering.tiers[0].tier,
        chunk_coder_config: { data_frags: 4, parity_frags: 2 }
    }))
```

Update to use Replicas:
```javascript
nb.api.bucket.read_bucket({ name:'first.bucket' })
    .then(res => nb.api.tier.update_tier({
        name: res.tiering.tiers[0].tier,
        chunk_coder_config: { replicas: 3 }
    }))
```

### Known Gaps
- https://github.com/noobaa/noobaa-core/pull/3973 ~~Spillover on write - tier for write is not considering available space (rebuild does)~~
- #4132 ~~Scrubber/Node-Rebuild - not creating new block for missing fragments~~
- Cloud Resource - parity fragments are created on cloud/internal-storage
- Update Tier Config / Spillover - moving chunks between tiers with different config still uses previous config

### Test plan
1. Data path (3R & EC) - R/W integrity, MD operations, S3 copy, Multipart uploads.
2. Data availability (3R & EC) - stop nodes and check read.
3. Spillover
4. Cloud
5. Changing policy
6. Rebuild
7. Stress (Veritas)
8. Performance
9. Capacity 
