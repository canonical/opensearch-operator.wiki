```mermaid
sequenceDiagram
opensearch_tls.py->>opensearch_tls.py: _request_certificate()
opensearch_tls.py->>opensearch_tls.py: generate_csr()
opensearch_tls.py->>opensearch_tls.py: secrets.put_object("CertType")
opensearch_tls.py->>TLSCertificatesRequiresV3: request_certificate_creation(csr)
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: _add_requirer_csr_to_relation_data(relation="certificates")
self-signed-certificates-operator->>self-signed-certificates-operator: _on_relation_changed()
self-signed-certificates-operator->>self-signed-certificates-operator: _configure()
self-signed-certificates-operator->>self-signed-certificates-operator: _process_outstanding_certificate_requests()
self-signed-certificates-operator->>TLSCertificatesProvidesV4: get_outstanding_certificate_requests()
TLSCertificatesProvidesV4->>self-signed-certificates-operator: _generate_self_signed_certificate(validity=self._config_certificate_validity)
self-signed-certificates-operator->>TLSCertificatesProvidesV4: set_relation_certificate()
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: _on_relation_changed()
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: get_provider_certificates()
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: _load_relation_data()
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: ProviderCertificate(..., expiry_notification_time = calculate_expiry_notification_time)
loop calculate_expiry_notification_time
    TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: if provider_recommended_notification_time: return provider_recommendation_time_delta
    TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: if requirer_recommended_notification_time: return requirer_recommendation_time_delta
end
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: add/update secret(label=f"{LIBID}-{csr_in_sha256_hex}",                    expire=self._get_next_secret_expiry_time)
TLSCertificatesRequiresV3->>TLSCertificatesRequiresV3: on.certificate_available.emit()
opensearch_tls.py->>opensearch_tls.py: on_certificate_available()
opensearch_tls.py->>opensearch_tls.py: secrets.put_object("CertType", event.chain, event.certificate, event.ca)
```