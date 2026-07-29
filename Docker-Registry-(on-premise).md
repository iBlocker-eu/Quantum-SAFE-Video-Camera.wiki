Create docker-compose.yml

services:
  
 registry:
    image: registry:2
    restart: always
    ports:
    - "5000:5000"
    volumes:
    - /opt/registry/data:/var/lib/registry
    - /opt/registry/certs:/certs
    - /opt/registry/auth:/auth
    environment:
#      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: "Registry Realm"
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd