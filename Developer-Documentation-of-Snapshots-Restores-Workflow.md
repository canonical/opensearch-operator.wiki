This guide documents the OpenSearch charm’s design and runtime flow for:
* **Object storage credentials** (S3/Azure/GCS)
* **Repository creation / verification / cleanup**
* **Snapshot create / list / restore actions**
* **Large deployments:** propagating credentials from main orchestrator to other apps via peer-clusters
# Need to know before starting:
## Storage Backends and Types
The active storage backend is represented by ObjectStorageType:
* Direct integrator (main orchestrator / simple deployment): s3, azure, gcs
* Peer-cluster propagated (non-main orchestrator apps): s3-pcluster, azure-pcluster, gcs-pcluster
* Error state: conflict (more than one integrator attached)
## Storage Configuration Resolution

`get_storage_type()` determines the “active backend” at runtime.

**Main orchestrator / simple deployment**
* checks relations: S3, Azure, GCS
* if none exist: None
* if more than one exists: CONFLICT 
* else returns the single attached backend type (S3 / AZURE/GCS)

**Non-main orchestrator (large deployment)**

Non-main orchestrator apps do not attach storage integrators directly. They receive credentials via **peer-cluster** relation.
Reads peer-cluster payload from **opensearch_peer_cm.rel_data(peek_secrets=True)**:
* if credentials contain s3 -> S3_PCLUSTER
* if credentials contain azure -> AZURE_PCLUSTER
* if credentials contain gcs -> GCS_PCLUSTER

**get_storage_config**

Returns an ObjectStorageConfig for the resolved type:
* S3: via `s3_requirer.get_s3_connection_info()` -> S3RelData.from_relation(...)
* AZURE: via `azure_requirer.get_azure_storage_connection_info()` -> AzureRelData.from_relation(...)
* GCS: via `gcs_requirer.get_gcs_storage_connection_info()` -> GCSRelData.from_relation(...)

For S3/AZURE/GCS PCLUSTER types:
It returns the **credentials.backend** as plaintext which is embedded in peer-cluster relation payload.

## Repository Names

Repository names are fixed by the storage type:
* s3 / s3-pcluster -> s3-repository
* azure / azure-pcluster -> azure-repository
* gcs / gcs-pcluster -> gcs-repository

## Retry & Failure Behavior

Many operations are retried 3 times with fixed 3 seconds delay:
* repository creation/removal
* snapshot create
* restore
* close indices
* list/get snapshots
* repository existence checks
* in-progress checks
* cleanup keystore

## S3 Custom CA Handling

S3 supports an optional **tls_ca_chain**. The charm stores this chain in **opensearch cert path/cacerts.p12**. The base alias is named as  **s3-snapshots-gateway**.

**Rules:**

* If the same CA chain is already stored (order-independent comparison), skip re-importing.
* If chain differs: remove old alias family (prevents “already exists” errors) and import new chain.
* If no chain is provided and one exists: remove it.

Comparison is done by normalizing certificate blocks and comparing them as unordered sets.

# Architecture Overview

The system has two parts:

## 1) OpenSearchSnapshotEvents

Handles all the events regarding backup/restore actions and object storage integrators. 
* relation changes (S3/Azure integrators)
* relation changes across peer-clusters (large deployment)
* repository create/verify/cleanup
* charm action entrypoints: create/list/restore

## 2) OpenSearchSnapshotsManager

Implements all the necessary methods regarding the backup/restore process.
* storage type & config selection
* repository lifecycle: create_repository, ensure_repository, remove_repository, verify_repository
* snapshot operations: create_snapshot, list_snapshots, get_snapshot
* restore operations: close_snapshot_indices_open_in_cluster, restore_snapshot
* S3 CA chain storage/rotation: store_s3_ca, remove_s3_ca, compare logic
* cleanup helpers: cleanup_keystore, cleanup

## 1. Backup Credential Change Flow (Main Orchestrator / Simple Deployments)

<img width="1564" height="2176" alt="image" src="https://github.com/user-attachments/assets/dd0b6352-2ec3-4222-b362-38287cce0f17" />


**_on_backup_credentials_changed(event)**

It only runs on the main orchestrator. Triggered by  s3_requirer.on.credentials_changed or azure_requirer.on.storage_connection_info_changed or gcs_requirer.on.storage_connection_info_changed. 

### **a. Ensure deployment type**

* check if deployment description exists, if not defer event until getting a deployment description.
* If deployment description exist but not main orchestrator, raise BackupRelShouldNotExist

### **b.  Determine storage type**

* if there is no storage type, it  returns.
* if CONFLICT(more than one storage integrator is related) detected, the leader sets app  to Blocked with the BackupRelConflict status, then event defers and return

### **c. Validate config completeness**

The config is fetched through the snapshot manager as shown in below:
* object_storage_config = snapshots_manager.get_storage_config(object_storage_type)
If the configuration is **missing or incomplete**, the leader sets App to Blocked with the **BackupRelDataIncomplete** status.

### **d. Verify credentials**

For all storage types, credentials are verified by reaching the provided bucket/container by using Cloud's SDKs.
* For S3, verify_s3_credentials(object_storage_config) is called.
* For Azure, verify_azure_credentials(object_storage_config) is called.
* For GCS, verify_gcs_credentials(object_storage_config) is called.
If verification fails, the unit leader sets App to Blocked with the **BackupCredentialIncorrect** status.

### **e. Write to OpenSearch keystore (+ optional S3 CA)**

**S3:**
* writes s3.client.default.access_key and s3.client.default.secret_key to the keystore
* optional CA chain: 
> * if CA is provided and differs from the existing one, store/rotate CA in cacerts.p12.
> * if CA is not provided, remove stored S3 CA (if any)

**Azure:**
* writes **azure.client.default.account** and **azure.client.default.key** to the keystore.

**GCS:**
* writes service_account_json in a file and provide the file path to create **gcs.client.default.secret_key** in the keystore.

After updating the keystore, a hot reload is required to make the latest changes take effect. Hence, `self.charm.opensearch_keystore_events.reload_event.emit()` is called.

### **f. Ensure repository (leader only)**

The leader unit calls **snapshots_manager.ensure_repository(type, config)**.
The `ensure_repository()` method:
* is only valid for direct types S3/AZURE/GCS.
* creates/updates the repository using create_repository but does not verify.
* finally checks if the repository exists via is_repository_created(...)

If `ensure_repository()` fails, it raises OpenSearchHttpError. Then the leader sets App to Blocked with BackupMisconfiguration.format(storage type, "integrator") status, then it **defers** the event and returns.

### **g. Verification of backup credentials for the cluster**

After `ensure_repository()` method succeeds, the **verify_backup_credentials** custom event is emitted. This event checks if all the nodes stored the latest credentials by checking the hashes. If the condition is met then it runs the `verify_repository()` method which lists the snapshots for the given repository.

<img width="1329" height="1584" alt="image" src="https://github.com/user-attachments/assets/d7087d8f-76c7-4e93-9026-dcc49f8ed052" />

**_on_verify_backup_credentials(event)**

This event runs on the main orchestrator leader after it ensured the repository.

**1. Build credential hash**

Builds a dict of the currently active backend credentials and hashes it:
* hash_credentials(json.dumps(sort_keys=True)) -> sha1

**2.  Ensure all peer-cluster units applied credentials**

For all relations under peer-cluster-orchestrator:

* iterate all remote units
* compare their unit databag key credentials_saved
* if any mismatch,  defer the event and return

**Note:** If any node does not have the latest credentials, "credentials_saved" flag will be different and this will block verify_repository operation in the main orchestrator.

**3. Verify repository**

Once all units confirm the same hash, call **snapshots_manager.verify_repository(type)** method which is implemented as listing snapshots: **GET /_snapshot/repo/_all**.

If verification fails, set the app to Blocked with BackupMisconfiguration(...) status and defer the event. Otherwise, clear the BackupMisconfiguration(...) status.

### **g. Refresh Peer Cluster Provider Relation Data**

After `ensure_repository()` is succeeded, peer cluster relation change is triggered and this updates data on the consumer side by broadcasting to all related clusters.

## 2. Backup Credential Gone Flow (Main Orchestrator / Simple Deployments)

<img width="1480" height="1493" alt="image" src="https://github.com/user-attachments/assets/8dbe9814-d997-42d5-bbd2-d157ffd04a96" />

**_on_backup_credentials_gone(event)**
Triggered by:
* s3_requirer.on.credentials_gone
* azure_requirer.on.storage_connection_info_gone

### **a. Clear statuses (leader only)**
Clears BackupRelShouldNotExist, BackupRelDataIncomplete and BackupMisconfiguration(...) statuses.

### **b.  Cleanup keystore and repository**

Calls snapshots_manager.cleanup(type, keystore_entries, remove_repository=True) method to clean the stored keystore credentials and remove repository.
The cleanup method does:
* remove keystore entries via `cleanup_keystore()` with retries.
* delete repository (only for leader) and ignore repository_missing_exception if repository is not available during cleanup.

If cleanup fails, the leader sets BackupCredentialCleanupFailed and **defer** the event.

### **c.  Cleanup S3 CA (if stored)**

If S3 and S3 CA is stored, remove CA from **cacerts.p12**.

### **d. Reload keystore and refresh relation data**

After cleanup of the credentials, perform a hot reload using `self.charm.opensearch_keystore_events.reload_event.emit()`. Then, trigger a peer_cluster relation changed event by calling peer_cluster_provider.refresh_relation_data(...).


## 3. Peer-Cluster Credential Propagation Flow (Large Deployments)

<img width="1511" height="2802" alt="image" src="https://github.com/user-attachments/assets/4a6a02a0-3c0b-4949-9ea7-3ba1785e8c1e" />


**_on_peer_clusters_relation_changed_for_snapshots(event)**

This event only runs on the requirer part of OpensearchPeerCluster.

### **a. Ensure deployment type**

It checks if deployment description exists, if not defer event until getting a deployment description.

### **b. Read orchestrator payload**

The main orchestrator broadcasts credentials over peer-clusters; consumers parse the broadcast payload. Hence, when _on_peer_clusters_relation_changed is emitted, the backup credentials which are given below are retrieved by parsing the PeerCluster relation databag.

* S3 dict: access_key, secret_key, optional s3_tls_ca_chain
* Azure dict: storage_account, secret_key
* GCS dict: secret_key

### **c. Conflict handling**

If more than one credential of S3/Azure/GCS is present in the payload, an error is logged and **nothing is done**.

### **d. Apply credentials + cleanup the other backend**

If only S3 credentials are provided in the PeerCluster relation databag, the following operations are done in order:

1. cleanup Azure  and GCS keystore entries
2. write S3 keystore entries
3. store optional S3 CA if provided
4. reload keystore

If Azure provided:

1. cleanup S3 and GCS keystore entries
2. remove S3 CA if peer payload does not include CA
3. write Azure keystore entries
4. reload the keystore

If GCS provided:

1. cleanup S3 and Azure keystore entries
2. remove S3 CA if peer payload does not include CA
3. write GCS keystore entries
4. reload keystore

Call `set_credentials_saved()` method by setting the "**credentials_saved**" flag storing the hash of the latest credentials dict in the PeerCluster relation databag.

**Note:** It is observed that keystore.reload operation is enough for CA changes to take effect, although there is no hot reload mechanism mentioned for Java truststore in the upstream documentation.

### **e. No creds in payload**
If none of S3, Azure or GCS credentials are provided:

* cleanup both S3 and Azure keystore keys
* remove S3 CA if stored
* reload keystorecall set_credentials_saved method by removing the "credentials_saved" flag from the PeerCluster relation databag.

## 4. Peer-Cluster Relation Gone Flow (Large Deployments)

<img width="1467" height="1420" alt="image" src="https://github.com/user-attachments/assets/cacd8d40-4e40-4b0c-9e35-f53a33eb23ec" />


**_on_peer_clusters_relation_departed_for_snapshots(event)**


If the relation to the orchestrator is gone:
* If the charm believes the main orchestrator is still reachable and the relation still has units (scale-down scenario), it does not clean up.
* Otherwise:
> * cleanup S3 and Azure and GCS keystore entries
> * remove S3 CA if stored
> * reload keystore

## 5. Action Workflows

All actions are **leader-only** and run through shared pre-checks.

<img width="1590" height="3207" alt="image" src="https://github.com/user-attachments/assets/3852f54c-678f-4c89-8cc4-c69dbf3f2cf2" />



### Shared pre-checks:_action_missing_pre_requisites(report_running_operations=True)

Fails early if:

* not leader -> must run on leader
* deployment not ready
* upgrade in progress
* no backend relation -> “Missing relation with an object storage integrator.”
* backend conflict
* OpenSearch not reachable and no alt_hosts


Repository readiness gate:

* If backend is NOT a peer-cluster type, it requires:

> * `get_storage_config()` is not None
> * repository created (`is_repository_created()`)

* Cluster safety gate (if report_running_operations=True):

> * health must not be:

> > * RED
> > * YELLOW_TEMP (relocating/initializing)
> > * UNKNOWN


> * must not have snapshot or restore already in progress:

> > * `is_snapshot_in_progress()` uses _snapshot/_status
> > * `is_restore_in_progress()` uses _cat/recovery filtering type=snapshot and stage=open


### create-backup action: _on_create_backup_action

**Flow:**
1. prerequisites check
2. set status: BackupInProgress
3. determine backend type
4. create_snapshot(type):
> * snapshot ID = datetime.now().strftime(OPENSEARCH_BACKUP_ID_FORMAT).lower()
> * exclude system indices: "*,-SYSTEM_INDICES..."
> * async snapshot operation: PUT /_snapshot/repo/id?wait_for_completion=false
> * Include cluster level metadata: include_global_state=True


5. sanity check:
> * fetch snapshot via get_snapshot(type, snapshot_id)
> * report state in action results


6. clear status: BackupInProgress


**Note:** The Snapshot creation is async (wait_for_completion=false). By this way, OpenSearch returns quickly with "accepted": true. The snapshot creation continues in the background and the code performs sanity checks by getting the `get_snapshot()` method which checks the existence of the snapshot.

### list-backups action: _on_list_backups_action

**Flow:**
1. prerequisites check
2. output must be json or table
3. list_snapshots(type):
> * GET /_snapshot/repo/_all
> * output sorted by snapshot id descending
4. results returned in requested format

### restore action: _on_restore_action

**Flow:**
1. prerequisites check
2. set status: RestoreInProgress
3. validate backup-id exists:
> * get_snapshot(type, snapshot_id) (handles snapshot missing)
4. close indices (so OpenSearch can restore them):
> * call close_snapshot_indices_open_in_cluster(snapshot)
> * determines open indices by:
> > * fetching current cluster indices via ClusterState.indices(...)
> > * filtering to indices in snapshot, not SYSTEM_INDICES, and currently open
> * close the indices: POST /index1,index2,.../_close
> * action fails if some indices could not be closed


5. restore snapshot:
> * synchronous operation: POST /_snapshot/repo/id/_restore?wait_for_completion=true
> * restore payload:
> > * exclude system indices: "*,-SYSTEM_INDICES..."
> > * do not include cluster global state
6. post-restore sanity check:
> * queries _cat/recovery?format=json which reflects in-progress shard recoveries 
> * filters to snapshot recoveries for the repository and snapshot
> * considers indices restored when restore is complete
> * returns expected_indices - restored_indices as “non restored”
7. if all restored:
> * run health apply (wait_for_green_first=True)
> * report success or success_with_warning if not GREEN within 30s
8. clear status: RestoreInProgress
