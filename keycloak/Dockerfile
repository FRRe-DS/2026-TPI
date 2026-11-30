# Keycloak con el realm de la cátedra ya cargado, para que todos los grupos
# levanten la misma configuración. Se publica en GitHub Packages (ghcr.io).
FROM quay.io/keycloak/keycloak:23.0.6

COPY realm-config/ /opt/keycloak/data/import/

# Base embebida (H2): sin Postgres aparte. El realm se importa en cada arranque.
# KC_HOSTNAME_STRICT=false: el emisor (iss) de los tokens es la URL con la que se
# llega a Keycloak. Si se usa otra, se define KC_HOSTNAME al correr la imagen.
ENV KC_HTTP_ENABLED=true \
    KC_HOSTNAME_STRICT=false \
    KC_HEALTH_ENABLED=true

EXPOSE 8080

ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
CMD ["start-dev", "--import-realm"]
