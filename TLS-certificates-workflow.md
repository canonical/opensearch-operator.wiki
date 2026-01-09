## OpenSearch TLS Management Process

In the OpenSearch charm, **TLS configuration is mandatory.** If certificates are not configured, the charm will enter a **blocked state** and will not start. To optimize deployment time, the TLS configuration process runs **in parallel** with the standard charm initialization.

### Key Concepts

To manage the security of the cluster, the charm handles three specific types of certificates. These are persisted using **Juju secrets** (as JSON structures containing the certificate, private key, CSRs, passwords, and subjects) to ensure data survives unit restarts or upgrades.

- **Admin User Certificate:** 
  - Identifies the admin user for cluster-level management and internal API interactions.
  - Managed and owned by the **Cluster Manager application leader**. Because this identity is shared across the cluster, the leader handles the generation and distribution for all units.
- **Unit HTTP Certificate:** 
  - Used by the HTTP server on each unit to provide secure HTTPS communication for clients.
  - Owned and managed at the **Unit level**. Each unit creates and stores its own unique secret (`unit-http`) to account for unit-specific metadata.
- **Unit Transport Certificate:** 
  - Facilitates secure node-to-node (internal) communication.
  - Owned and managed at the **Unit level**. Like the HTTP certificate, each unit generates and maintains its own dedicated secret (`unit-transport`).

The overall management lifecycle—from initial request to secret storage—is summarized in the diagram below. The specific implementation details for each phase are covered in the following sections.



```mermaid
sequenceDiagram
opensearch_tls.py->>opensearch_tls.py: _request_certificate()
opensearch_tls.py->>opensearch_tls.py: generate_csr()
opensearch_tls.py->>opensearch_tls.py: secrets.put_object("CertType")
opensearch_tls.py->>TLSCertificatesRequiresV3: request certificate creation (csr)
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3:  add requirer csr to relation data (relation="certificates")
self-signed-certificates-operator->>self-signed-certificates-operator: _on_relation_changed()
self-signed-certificates-operator->>TLSCertificatesProvidesV4: get outstanding certificate requests
TLSCertificatesProvidesV4->>self-signed-certificates-operator: generate self signed certificate (validity=self._config_certificate_validity)
self-signed-certificates-operator->>TLSCertificatesProvidesV4: set relation certificate
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: _on_relation_changed()
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: get provider certificates
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: ProviderCertificate(..., expiry_notification_time = calculate_expiry_notification_time)
loop calculate expiry notification time
    TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: provider_recommendation_time_delta or requirer_recommendation_time_delta
end
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: add/update secret(label=f"{LIBID}-{csr_in_sha256_hex}",                    expire=self._get_next_secret_expiry_time)
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: on.certificate_available.emit()
opensearch_tls.py->>opensearch_tls.py: on_certificate_available()
opensearch_tls.py->>opensearch_tls.py: secrets.put_object("CertType", event.chain, event.certificate, event.ca)
```


### on_tls_relation_created

<img width="1480" height="1262" alt="opensearch-tls-created" src="https://github.com/user-attachments/assets/5a98b3a7-3a8d-475d-9094-1deb7de5fafa" />


This hook is triggered as soon as the TLS relation is established, signaling that the charm can begin requesting certificates. The primary goal of this step is to generate Certificate Signing Requests (CSRs) and transmit them to the TLS provider.

The process follows a specific sequence of guards and conditional logic:

- The charm first checks if a charm upgrade is currently in progress. If so, the event is **deferred** to prevent configuration drift during the upgrade.
- The charm verifies if a `deployment_description` is configured for the application. If this description is missing, the event is **deferred** because the metadata required for the certificate subjects is not yet available.

Once these conditions are met, the logic diverges based on the unit's role:

**Leader Unit of the Main Orchestrator:** The leader unit is responsible for the cluster-wide admin user. It performs the following:

1. Generates the truststore password for the ca and keystore password specifically for the admin user.
2. Generates a CSR and **requests the Admin User certificate** from the TLS provider.

**Individual Units (All Units):** Every unit (including the leader) manages its own local certificates to ensure secure communication:

1. Generates its own unique **keystore passwords**.
2. Generates CSRs and **requests both the Unit HTTP and Unit Transport certificates** from the TLS provider.

This ensures that while the admin identity is managed centrally by the leader, the specific transport and HTTP layers are handled independently by each unit to include their own unique network metadata.



### on_certificate_available


<img width="1826" height="2465" alt="opensearch-certificate-available" src="https://github.com/user-attachments/assets/612c6e62-e32f-4bd3-b0bb-8e3f69790282" />

This hook executes once the TLS provider issues a signed certificate. Each certificate is delivered via a custom event containing the certificate and its corresponding CSR. The charm uses this event to synchronize Juju secrets, manage CA rotations, and apply the final configuration to the node configuration.

- **Secret Identification:** The charm runs `find_secret` to match the incoming CSR against stored secrets (`admin`, `unit-http`, or `unit-transport`).
- **Security Scoping:** Non-leader units are restricted to processing only unit-scoped secrets. If the incoming data is meant for an app-scoped secret (like the admin certificate), it is ignored by non-leaders.
- **Synchronization:** The charm compares the received certificate data with the values currently in the Juju secret. If they differ, the secret is updated to reflect the new state.
- **Read Stored CA and Store new CA**  The charm retrieves the `truststore-password` from the app-scoped admin secret. It uses OpenSSL to read `ca.p12` and calls `list_ca` to extract the specific "ca" alias. This ensures the primary CA is isolated even if the truststore contains multiple chains. Then it store the CA received from the event, the charm attempts to store it. Failure to store the CA results in a **deferral** of the event.
- **CA Rotation Logic:** If  we already had a CA and  it is now updated (or newly added), the charm triggers a **TLS CA rotation**: the unit updates `tls_ca_renewing` to True in unit databag, the charm status is updated, and an `opensearch_restart` event is called.
- **Persistence:** Signed certificates and keys received in the event are persisted in the keystore. On the first write, the full chain is also saved to `chain.pem` on the filesystem to facilitate direct API access for the Python `requests` module.
- **Relation Propagation:** The charm iterates through all `opensearch-client` relations to push the updated certificates to external clients.
- **Applying Configuration (`on_tls_conf_set`):**
  1. **Node Setup:** If the certificate is unit-scoped, the charm pulls the saved certificate secrets to apply node-level TLS settings. It also update the admin tls conf just in case in `opensearch.yml`.
  2. **Integrity Check:** The charm verifies that all TLS resources exist in both Juju secrets and the filesystem, and ensures the admin user configuration is finalized. If they are not configured the event will be deferred.
  3. **Reload vs. Restart:** The charm attempts to hot-reload the certificates via the OpenSearch API. If the API is unreachable or doesn't support the reload, a custom `opensearchRestart` event is emitted.
  4. **Finalization:** Once applied, the "TLS not configured" status is cleared and the rotation is marked as complete.


