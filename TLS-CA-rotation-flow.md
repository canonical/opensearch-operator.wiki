```mermaid
sequenceDiagram
tls_operator->>opensearch_tls.py: CertificateAvailableEvent
loop new CA?
    opensearch_tls.py->>opensearch_tls.py: store CA
end
opensearch_tls.py->>tls_operator: event.defer()
opensearch_tls.py->>opensearch_base_charm.py: on_tls_ca_rotation
opensearch_tls.py->>peer databag: "tls_ca_renewing"
opensearch_base_charm.py->>opensearch_base_charm.py: restart_opensearch
opensearch_base_charm.py->>opensearch_base_charm.py: post_start_init
opensearch_base_charm.py->>opensearch_tls.py: reset_ca_rotation_state
opensearch_tls.py->>peer databag: "tls_ca_renewed"
tls_operator->>opensearch_tls.py: CertificateAvailableEvent
opensearch_tls.py->>opensearch_tls.py: store_new_tls_resources
opensearch_tls.py->>opensearch_peer_clusters.py: refresh_relation_data
opensearch_tls.py->>opensearch_base_charm.py: on_tls_conf_set
opensearch_base_charm.py->>opensearch_tls.py: reload_tls_certs
opensearch_tls.py->>peer databag: delete "tls_ca_renewing" and "tls_ca_renewed"
opensearch_base_charm.py->>opensearch_tls.py: update_requests_ca_bundle
opensearch_base_charm.py->>opensearch_tls.py: remove_old_ca
```