Follows a suggestion for an initial free space policy. 
**At this stage, we deliberately chose not to implement coalescing/managing our own space on the agent as it would add complexity (freespace, fragmentation...) and dev time**

1. Admin would be able to define a policy for each bucket. That policy would define how much (Percentage ? Absolute Size?) he wishes to leave free.

2. Each agent, on startup would receive form the MD server the relevant policy. In case of policy change, it would be propagated to the agents as well. 

3. Each agent would sample its on disks, checking if its still in the safe zone. A small threshold to avoid overwriting will be enforced.

4. In case an agent would receive a write command which will violet the policy, an error OUT_OF_SPACE will be returned to the MD server. Upon receiving such an error the MD server will mark the node as RO and will not use it for allocation.

5. On an agent HB, the state of the agent (RO/W) will also be sent. 

6. In case of policy change which would cause violation (increasing the amount of free space needed to be saved), agents would need to evict blocks. the MD server would run over the blocks in the problematic agents, and will mark them as "need_to_be_evicted" in the DB. The build chunks worker, when encountering such a block will rebuild it and then issue a delete command to the corresponding agent for this block.

7. Since we want to speed up the rebuild process for such mentioned chunks, we would also save an in memory only map of need_to_be_evicted blocks. The build chunks worker will give priority to this list over its regular crawling. In case the MD server will fail, the data in the DB will be the failsafe.