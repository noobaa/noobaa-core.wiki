### How to enable Erasure Coding for a Bucket

1. Open the web console and write:
```
nb.api.bucket.read_bucket({name:'first.bucket'})
    .then(res => nb.api.tier.read_tier({
        name: res.tiering.tiers[0].tier
    }))
```
Replace the name `first.bucket` with the desired bucket name

2. Once the previous command worked you can run:
```
nb.api.bucket.read_bucket({name:'first.bucket'})
    .then(res => nb.api.tier.update_tier({
        name: res.tiering.tiers[0].tier,
        chunk_coder_config: { data_frags: 4, parity_frags: 2 }
    }))
```

3. That's it.