ObjectMD Schema changes:
1. Changed upload_started from 'date' to 'objectid'.
2. Validation of node.agent_config fails when it is null for hosted_agents - need to change from null to undefined.
