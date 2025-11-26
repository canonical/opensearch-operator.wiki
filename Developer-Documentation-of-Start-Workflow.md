# Developer Documentation of Start Workflow

## Key Concepts 
This section outlines the core concepts necessary for understanding the OpenSearch charm's deployment and operational lifecycle.

### Deployment Models

The OpenSearch charm supports two primary deployment types:

- **Simple Deployment:** OpenSearch is deployed as a **single Juju application** composed of multiple units, which collectively form the cluster.
- **Large Deployment:** The cluster is composed of **multiple Juju applications**. Each application is assigned a specific cluster role (e.g., **main-orchestrator**, **failover**, **data**).

### Cluster Communication and Relations

Cluster management is handled via specific Juju relations:

| Relation Name               | Purpose                                            | Scope                                                        |
| --------------------------- | -------------------------------------------------- | ------------------------------------------------------------ |
| `opensearch-peers`          | Manages communication within a single application. | **Peer relation** between units of the **same application**. |
| `peer-cluster-orchestrator` | Manages cross-application cluster coordination.    | Relation between the **orchestrator/failover** application and other cluster applications (e.g., data, ingest). |

### Unit Lifecycle and High Availability (HA)

To maintain **HA** and prevent data loss, the charm enforces a strict rule using a **lock mechanism**: **Only a single unit** is allowed to perform a lifecycle operation (start, restart, stop, join, or leave) at any given time.

## The Start Process 

The OpenSearch unit start process is triggered by the **`start` Juju event**.

## `_on_start` Execution Steps

This function manages the initial readiness and coordination checks before attempting a service start.

1. **Check Start Directives and Peers:**

   - Call `_apply_peer_cm_directives_and_check_if_can_start`.
   - This fetches the deployment description and calls `opensearch_peer_cm.can_start` to check for any **blocking directives**.
   - It then calls `__get_nodes(False)` to discover existing cluster nodes via relations (not localhost, as OpenSearch isn't running yet).
   - **Note:** Inside `__get_nodes`, if the unit is a **leader data node** and the security index is not initialized, an empty list of nodes `[]` is returned.
   - If any issue is found, the start event is **deferred**.


<img width="1069" height="763" alt="image-20251126125949155" src="https://github.com/user-attachments/assets/2e9e2875-b146-4c3a-946d-1cfff2af0af1" />

2. **Verify TLS and Admin User:**

   - Check for two conditions:
     - **Admin User Configured:** Verifies the `admin_user_initialized` flag in the application databag.
     - **TLS Fully Configured:** Checks that all certificates are available and configured (`all_certificates_available` and `all_tls_resources_stored`).
   - If not fully configured, the event is **deferred**.
<img width="826" height="617" alt="image-20251126125913580" src="https://github.com/user-attachments/assets/f6f3c567-0ada-4407-ae0b-e612459d6b07" />

3. **User Management (Non-Leader):**

   - If the unit is **not the leader**, it deletes OpenSearch's default users and creates the required users for the charm.

4. **Configure HTTP API:**

   - Call `OpenSearchConfig.set_client_auth` to configure `opensearch.yaml`, enabling the HTTP API, and authentication using TLS and basic authentication.

5. **Check if we have a data node:**

   - Verifies if the cluster is configured with at least one data node, this is important since the data node are the ones initializing the system index. If there is no data node, the charm will be blocked  and event deferred.

<img width="1368" height="638" alt="image-20251126131801857" src="https://github.com/user-attachments/assets/064bc43e-0d96-45bd-87b4-c4334c5d6441" />


6. **Lock Handling and Data Node Selection:**

   - Determine if the unit can **ignore the lock**. This is possible if:
     - It is the **only data node** in the cluster.
     - The **main orchestrator** has selected it as the **first data node** to start (required for security index initialization).
   - Data nodes communicate their readiness to the main orchestrator by setting `first_data_node` in their application databag.
   - The main orchestrator chooses one and sets the `first_data_node` in its own application databag.
   - The **start event** is emitted:
     - With `ignore_lock=True` if selected as the first data node.
     - With `ignore_lock=False` otherwise.

<img width="1114" height="720" alt="image-20251126133732405" src="https://github.com/user-attachments/assets/eaf505b5-4a6e-4239-8e78-e34ce2821471" />



## `_start_opensearch` Steps

This function manages the actual service start and post-startup configuration.

- **Pre-Check:** If the OpenSearch service is already running, it skips to `_post_start_init`.

1. **Clear Status:** Clear the "started" flag in the unit databag.
2. **Readiness Check:** Call `can_service_start`. This checks: profile requirements, deployment description, admin user configuration, if the unit is the main orchestrator, and waits for a permanent cluster status.
3. **Acquire Lock:** Acquire the lock (stored as a document in the `.charm_node_lock` index). The lock is ignored only if `ignore_lock=True` was passed.
4. **Lock Failure:** If the lock is acquired, but a failure is detected, the lock is released, and the failure is reported.
5. **Configure OpenSearch:** Get cluster nodes using `localhost=False` and configure `opensearch.yaml` with the list of discovered nodes.
6. **Start Service:** Start the OpenSearch service, wait for a **200 OK** response, and then proceed to `_post_start_init`.


<img width="1605" height="1351" alt="image-20251126140543935" src="https://github.com/user-attachments/assets/e1a02fd9-0a11-4afa-af56-5eb39b375acf" />


## `_post_start_init` Steps

This function finalizes the start process and cleans up temporary states.

1. **Security Index Initialization:** Check if the unit is the designated data node to initiate the security index. If so, call `_initialize_security_index`.
2. **Final Cluster Check:** Verify OpenSearch is up, get the cluster nodes, and ensure the current unit is included in the node list.
3. **Clean Up:**
   - Release the lock.
   - Clean the bootstrap contributor key.
   - Delete OpenSearch exclusions (which were used to prevent shard allocation during a restart).
4. **Mark Started:** Set the "started" flag in the unit databag.
5. **Apply Fixes:** Modify specific properties on certain OpenSearch indexes.
6. **Open Port:** Open the necessary port on the Juju unit.

<img width="1807" height="1242" alt="image-20251126144313719" src="https://github.com/user-attachments/assets/297cbc7a-c395-4e5e-be93-2e374577471b" />



