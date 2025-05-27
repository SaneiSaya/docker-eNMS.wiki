##DEPRICATED, PLEASE USE NGINX - We will keep these instructions here so that if you choose Traefik you can use this guide but we no longer support it as it slows down some functions

You will need to install Traefik and Hashicorp vault before installing eNMS. You can follow the vendor recommendations for both and use version 1 in Hashicorp. You will need the keys to the vault so that you can place them in the file for eNMS to unseal it.

Hashicorp Vault [https://hub.docker.com/r/hashicorp/vault](https://hub.docker.com/r/hashicorp/vault) 

Here are the custom instructions for Traefik with port 5000 exposed for eNMS. 

## NGINX Setup

The Nginx folder should be placed in /opt/docker/nginx. You must create the following directories before you up the container for TLS to work properly.

```
sudo mkdir -p /opt/docker/nginx/ssl
cd /opt/docker/nginx
```

Place the files like this

```
/opt/docker/nginx
   |--docker-compose.yml
   |--custom-nginx.conf
   |ssl/
      |--yourcert.crt
      |--yourcert.key
```

Create the docker network

```
docker network ls | grep nginx_proxy || docker network create nginx_proxy
```

Create Docker file to run without certificates to get started

nano /opt/docker/nginx/docker-compose.yaml

```
version: '3.8'
services:
  nginx:
    image: nginx:latest
    restart: always
    ports:
      - "80:80" # Expose Nginx on port 80 of the host
#      - "443:443" # Expose Nginx on port 443 of the host
      - "8000:8000" #eNMS-Scheduler
    volumes:
      - ./custom-nginx.conf:/etc/nginx/conf.d/default.conf
      - /opt/docker/nginx/ssl:/etc/nginx/ssl
    networks:
      - nginx_proxy

networks:
  nginx_proxy:  # Make sure this name matches the network name in the services section
    external: true
``` 
Now add your custom configuration 

sudo nano /opt/docker/nginx/custom-nginx.conf

```
server {
    listen 80;
###    listen 443 ssl;
    client_max_body_size 50M;
    server_name servername.com; ###doesn't need to resolve if you want to use the ip address

    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    gzip_proxied no-cache no-store private expired auth;
    gzip_min_length 1000;
    gunzip on;

    ssl_certificate /etc/nginx/ssl/yourcert.crt;
    ssl_certificate_key /etc/nginx/ssl/yourcert.key;

    # Enforce TLS 1.2 and TLS 1.3 only
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://enms:5000/;
        proxy_buffering off;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location ~ ^/terminal(.*)$ {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Host $host;
        rewrite ^/terminal(.*)/?$ / break;
        rewrite ^/terminal(.*)/(.*)$ /$2 break;
        proxy_pass http://enms:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

# New server block for enms-scheduler
server {
    listen 8000;
    client_max_body_size 50M;

    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    gzip_proxied no-cache no-store private expired auth;
    gzip_min_length 1000;
    gunzip on;

    location / {
        proxy_pass http://enms-scheduler:8000/;
        proxy_buffering off;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Check the build

Proceed to eNMS docker build


DEPRICATED TRAEFIK BUILD - Not required

## Traefik Setup

The Traefik folder should be placed in /opt/docker/traefik. You must create the following directories before you up the container for TLS to work properly.

## Dynamic Folder and Cert Folder for TLS

```


cd /opt
mkdir docker
cd docker
mkdir traefik
cd /opt/docker/traefik
```

```
mkdir dynamic

cd dynamic

nano certs-traefik.toml
```

```
[[tls.certificates]]
  certFile = "/etc/certs/cert.cert"
  keyFile = "/etc/certs/cert.key"
  stores = ["default"]
  [tls.options]

  [tls.options.default]
    minVersion = "VersionTLS12"

  [tls.options.mintls13]
    minVersion = "VersionTLS13"
[tls.options]

  [tls.options.default]
    maxVersion = "VersionTLS13"

  [tls.options.maxtls12]
    maxVersion = "VersionTLS12"
[tls.options]
  [tls.options.default]
    cipherSuites = [
      "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256"
    ]
```

save
  
cd..

mkdir certs

cd certs
  
openssl req -x509 -nodes -days 3365 -newkey rsa:4096 -keyout cert.key -out cert.crt

## Create the docker-compose.yml

```
cd /opt/docker/traefik
nano docker-compose.yml
```

```
version: '3'
services:

# Traefik: https://hub.docker.com/_/traefik
  traefik:
    image: "traefik:latest"
    container_name: traefik
    restart: always
    command:
      - "--log.level=DEBUG"
      - "--api.insecure=true"
#      - "--api=true"
      - "--providers.docker=true"
      - "--providers.docker.watch=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.http.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.http.http.redirections.entrypoint.scheme=websecure"
      - "--entrypoints.enms.address=:5000"
      - "--entrypoints.https=true"
      - "--entrypoints.websecure.address=:443"
    ports:
      - "80:80"
      - "8080:8080"
      - "443:443"
      - "5000:5000"
    volumes:
      - "/opt/docker/traefik/dynamic/certs-traefik.toml:/etc/certs/certs-traefik.toml"
      - "/opt/docker/traefik/certs:/etc/certs"
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
    labels:
     # - "traefik.http.middlewares.test-redirectregex.redirectregex.regex=^https://localhost/(.*)"
       # global http -> https redirect
      - "traefik.http.routers.http-catchall.rule=hostregexp(`{host:.+}`)"
      - "traefik.http.routers.http-catchall.entrypoints=websecure"
      - "traefik.http.routers.http-catchall.middlewares=redirect-to-https@docker"
#      - "traefik.http.routers.librenms.middlewares=librenms.traefik-forward-auth@docker"
      - "traefik.http.routers.http-catchall.service=api@internal"
      - "traefik.http.middlewares.redirect-to-https.redirectscheme.scheme=websecure"
      - "traefik.http.middlewares.redirect-to-https.redirectscheme.permanent=true"
      - "traefik.http.middlewares.traefik-forward-auth@docker"
      - "traefik.http.middlewares.traefik-forward-auth.forwardauth.address=http://traefik-forward-auth:4181"
      - "traefik.http.middlewares.traefik-forward-auth.forwardauth.authResponseHeaders=X-Forwarded-User"
      - "traefik.http.services.traefik-forward-auth.loadbalancer.server.port=4181"
    networks:
      - traefik_proxy
      - default
    # Logging options: where to log
    logging:
      options:
        max-size: '12m'
        max-file: '5'
      driver: json-file


#  whoami:
#    image: "traefik/whoami"
#    labels:
#      - "traefik.enable=true"
#      - "traefik.http.routers.whoami.rule=Host(`server ip address`)"
#      - "traefik.http.routers.whoami.entrypoints=websecure"
#      - "traefik.http.routers.whoami.middlewares=traefik-forward-auth@docker"

networks:
  traefik_proxy:
    external:
      name: traefik_proxy
  default:
    driver: bridge
```

Create the docker-compose.yml with nano or your favorite editor to docker-compose up -d the Traefik container. The first time it try to start you will be prompted to create the network. You can copy/paste the command it gives to build out the Trafik network in docker. 

