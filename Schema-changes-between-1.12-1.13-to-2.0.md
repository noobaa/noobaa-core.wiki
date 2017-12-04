### ObjectMD
- Changed upload_started from `date` to `objectid`.

### DataChunk
- Extracted digest_type, cipher_type, compress_type to chunk_config
- Changed all base64 to binary to reduce size
- Added frags list and frag_size

### DataBlock
- Replace fragment details with frag id
- Remove digest_type and digest as the chunk holds it now

### Tier
- Added chunk_config link

### ChunkConfig
- New DB collection with immutable configurations
- 2 default configs are created on system creation

### Node
- Validation of node.agent_config fails when it is null for hosted_agents - need to change from null to undefined.

