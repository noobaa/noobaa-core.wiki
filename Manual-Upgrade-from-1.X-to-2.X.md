## Mongo Considerations / Conversions needed 
- Mongo Upgrade should update pointer to buckets for object_parts

- Object_md indexes change: Added another property (_id) to existing index bucket_key_deleted_upload_started.
The _id key was added at the end of the index in order to remain compliant to all of the previous queries.
This index is required by the query find_objects_by_prefix_and_delimiter. 
It is used in order to sort, emit and as a query parameter on which we do $gt.

