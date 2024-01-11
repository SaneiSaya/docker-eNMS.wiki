You will need to install Traefik and Hashicorp vault before installing eNMS. You can follow the vendor recommendations for both and use version 1 in Hashicorp. You will need the keys to the vault so that you can place them in the file for eNMS to unseal it.

Hashicorp Vault [https://hub.docker.com/r/hashicorp/vault](https://hub.docker.com/r/hashicorp/vault) 

Here are the custom instructions for Traefik with port 5000 exposed for eNMS. 

# Traefik Version 2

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

Use the attached docker-compose.yml to docker-compose up -d the Traefik container. The first time it try to start you will be prompted to create the network. You can copy/paste the command it gives to build out the Trafik network in docker. 