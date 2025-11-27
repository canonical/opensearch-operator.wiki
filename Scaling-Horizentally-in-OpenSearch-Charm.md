

This guide details the OpenSearch charm's design for **horizontal scaling**.

- **Scale Up:** Triggered when a user adds one or more units (`juju add-unit`).
- **Scale Down :** Triggered when a user deletes one or more units (`juju remove-unit`).

## Scaling Horizontally Down

The scale-down process is a bit tricky since users can remove a single unit, multiple units, or the entire application. It also accounts for the possibility of a cold restart after unit removal.

### Important

Before doing any scale down operation on the cluster, it is very important to follow the checklist illustrated in the [[How to safely scale down](https://charmhub.io/opensearch/docs/h-horizontal-scaling)](https://charmhub.io/opensearch/docs/h-horizontal-scaling). This makes sure that we don't perform any scale down operation on a cluster that is not healthy.



Based on the [[Charm lifecycle](https://discourse.charmhub.io/t/charm-lifecycle/5938)](https://discourse.charmhub.io/t/charm-lifecycle/5938) chart, the first event that will be received by our charm is `*-relation-broken`event. 



### _on_peer_relation_departed

Based on the [[Charm lifecycle](https://discourse.charmhub.io/t/charm-lifecycle/5938)](https://discourse.charmhub.io/t/charm-lifecycle/5938) chart, the first event that will be received by our charm is `*-relation-broken` event. This handler manages the initial coordination when a unit is leaving the peer relation.

1. First, We return immediately if the unit is **not the leader** or if `planned_units` is **zero** (meaning the application is being removed or is the last unit).
2. **Node Check:** Defer the event if the OpenSearch node is **not up**. `is_node_up` verifies both **TCP reachability** and a **200 OK** response to a `GET /` request.
3. We also defer if the deployment description is unavailable, as it is required to update the departed unit.
4. The the cluster topology will be updated according to this flow:
   - Calculate the **remaining nodes** by excluding the departing unit, and using `__get_nodes`.
   - Compare our results with the `planned_units`
   - **Defer** if the counts do not match, indicating other units haven't fully left the cluster yet.
   - If counts match, call `_compute_and_broadcast_updated_topology`. This updates the `nodes_config` in the peer databag, reconfigures `opensearch.yaml`, and restarts the service if necessary.
5. **Exclusions:** Clean exclusions on the departing node to prevent it from being allocated shards.

<img width="1524" height="1139" alt="image-20251127172039799" src="https://github.com/user-attachments/assets/53f57a5b-e8ed-49e2-b1d3-a9f7b1eae03e" />


### _on_opensearch_data_storage_detaching

This event fires **before** storage is detached. Since this operation cannot be stopped by the user nor the charm once initiated, the charm is designed to prevent data loss. OpenSearch charm is therefore designed to prevent data loss in such cases and also inform the user in case there is guarantees in High Availability.



1. **Acquire Lock:** Attempt to acquire the **charm lock**. This acts as a critical safeguard, ensuring **only one unit is removed at a time** to maintain HA.
2. **Leader Check and Topology Update:**
   - **If `planned_units` ≥1** (not deleting the whole application):
     - The leader recalculates the remaining nodes.
     - It calls `compute_and_broadcast_updated_topology`.
   - **If `planned_units` =0** (deleting the whole application or preparing for a cold restart):
     - The charm **clears statuses** in the databag (e.g., `nodes_config`, `security_index_initialized`) if it is the last data node, preventing blocks on a potential future restart.
     - If the unit is the last unit of the main orchestrator, it **demotes the main orchestrator**.
3. **Cluster Manager Check:** Check that at least **one cluster manager node** remains. If not, the process is stopped, and an error is raised to prevent loss of cluster state.
4. **Service Shutdown (if safeguards passed):**
   - **Flush Operation:** Run a `flush` operation to persist all in-memory operations to the filesystem.
   - **Stop OpenSearch:**
     - The stop process checks if the service is up.
     - If it is **not the last node**, it is excluded from allocation and added to voting exclusions.
     - Wait for **shard reallocation** until a permanent cluster status is achieved.
     - Stop the service and remove the "started" field from the application databag.
5. **Final Safeguard:** Check the cluster state after stopping the service. An error is thrown if the state is unhealthy, warning the user of potential data loss.
6. **Release Lock:** Release the charm lock.

<img width="1524" height="1511" alt="image-20251127175749120" src="https://github.com/user-attachments/assets/e4d1b061-d591-4a5f-8fb4-5cc46ba96f72" />



## Scaling horizontally Up 

The scale-up process largely follows the logic of the **Start Workflow** but incorporates checks specific to a new unit joining an existing cluster.


The process starts with the `on_peer_relation_changed` event.

1. **Initial Checks:**
   - Check if the OpenSearch node is already up (it won't be, as the unit is newly joined).
   - If the unit is a provider or consumer of the main orchestrator, it refreshes the relation data and updates its application databag. At this step we want this unit to get all the data that other units are currently having. 
2. **Configuration Update:**
   - If the `nodes_config` details are present in the databag, the service is restarted to incorporate the new unit's configuration.
3. **Requirements and Clean Up:**
   - Check deployment requirements from the profiles manager. This means that we check requirements of the current profile, for example we check the values of `sysctl` kernel parameters.
   - Clean up any existing exclusions.

The next steps will follow mainly the start workflow explained in [[Wiki](https://github.com/canonical/opensearch-operator/wiki/Developer-Documentation-of-Start-Workflow)](https://github.com/canonical/opensearch-operator/wiki/Developer-Documentation-of-Start-Workflow)