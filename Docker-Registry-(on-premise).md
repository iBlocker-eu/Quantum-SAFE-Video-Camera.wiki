### Create docker-compose.yml
```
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
```

### Create users file
```
mkdir -p /opt/registry/auth
docker run --entrypoint htpasswd httpd:2 -Bbn iblocker Test*1234 > /opt/registry/auth/htpasswd
```

### Config TLS
 ```
mkdir -p /opt/registry/certs
 openssl req -newkey rsa:4096 -nodes -keyout /opt/registry/certs/domain.key \
       -x509 -days 3650 -out /opt/registry/certs/domain.crt \
       -subj "/C=RO/ST=Bavaria/L=Rosenheim/O=MyOrg/CN=192.168.178.70"
```
* replace 192.168.178.70 with your_domain.com


Add the certifcate on every machine which should use the registry (.55) 
   from .70 to client .55:    ```scp /opt/registry/certs/domain.crt iblocker@192.168.178.55:/home/iblocker```
 
   On client .55: ```nv /home/iblocker/domain.crt /etc/docker/certs.d/192.168.178.70:5000
   rc-service  docker restart```
