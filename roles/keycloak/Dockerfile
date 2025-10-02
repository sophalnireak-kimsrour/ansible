FROM quay.io/keycloak/keycloak:26.0.5 as builder

# Enable health and metrics support
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true

# Configure a database vendor
ENV KC_DB=postgres

# Make working directory
WORKDIR /opt/keycloak

# For demonstration purposes only, please make sure to use proper certificates in production instead
RUN keytool -genkeypair -storepass password -storetype PKCS12 -keyalg RSA -keysize 2048 -dname "CN=server" -alias server -ext "SAN=dns:localhost,IP:127.0.0.1" -keystore conf/server.keystore

# Custom theme keycloak
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak as production

WORKDIR /opt/keycloak

COPY --from=builder /opt/keycloak /opt/keycloak/

# Start dev server
ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
