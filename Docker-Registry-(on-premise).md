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


### Config TLS
 ```
mkdir -p /opt/registry/certs
 openssl req -newkey rsa:4096 -nodes -keyout /opt/registry/certs/domain.key \
       -x509 -days 3650 -out /opt/registry/certs/domain.crt \
       -subj "/C=RO/ST=Bavaria/L=Rosenheim/O=MyOrg/CN=192.168.178.70"
```
* replace 192.168.178.70 with your_domain.com


Add the certifcate on every machine which should use the registry (.55) 
  ```scp /opt/registry/certs/domain.crt iblocker@192.168.178.55:/home/iblocker```
 
   On client .55: ```nv /home/iblocker/domain.crt /etc/docker/certs.d/192.168.178.70:5000``` then ```rc-service  docker restart```



### Create users file
```
mkdir -p /opt/registry/auth
docker run --entrypoint htpasswd httpd:2 -Bbn iblocker test1234 > /opt/registry/auth/htpasswd
docker-compose up -d
```



### Test
Add ```DOCKER_OPTS="--insecure-registry=192.168.178.70:5000"``` in ```/etc/conf.d/docker``` and ```rc-service docker restart```.
 (both registry server=.70 and client .50).

Or add it in /etc/docker/daemon.json:

```
{
  "iptables" : false,
   "insecure-registries": [
    "192.168.178.70:5000"
  ],
  "ip6tables" : false,
  "firewall-backend": "nftables"
}
```

Then  ```docker login 192.168.178.70:5000```   # insert user/password: ```iblocker/test1234``` 



### Using the registry

 #### Tag the local image

```
docker tag iblocker/qrcode:v2.0.3  192.168.178.70:5000/iblocker/qrcode:v2.0.3
```

#### Push the image to registry
```
docker push 192.168.178.70:5000/iblocker/qrcode:v2.0.3
```

#### List the content 
```
curl -u iblocker:test1234 http://192.168.178.70:5000/v2/_catalog
 -> {"repositories":["iblocker/qrcode","iblocker/vpn"]}
```

#### Image details
```
curl -u iblocker:Test*1234 http://192.168.178.70:5000/v2/iblocker/qrcode/tags/list
 -> {"name":"iblocker/qrcode","tags":["v2.0.3"]}
```
