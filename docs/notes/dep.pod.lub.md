---
id: oiz8aj6v8xoar41o9os7x47
title: LUB Pod deployment
desc: ''
updated: 1754058645061
created: 1754038852461
---
## Prerequisites
![[dep.pod.pre.lub]]

## Pod creation
### Create POD object for LUB

```powershell
podman pod create --name LUB --hostname api-lub --network backend_net
```
### Create the CUB `sidecar` container

```powershell
podman container create --name "CUB" --network backend_net --network-alias=api-cub --pod LUB redis/redis-stack-server:7.2.0-v15
```

### Create the LUB container


```powershell
podman create --name "LUB-RS" --network backend_net  --network-alias=api-lub --env-file "./lub.env"  --secret creds-lub-1,target=/creds/X509-cert-LUB-1.pem --secret jwt.key.private,target=/keys/jwt-key --pod LUB --secret jwt.key.pub,target=/keys/jwt-key.pub --publish 8080:8080 api-login:latest
```
> **Note:**  
  Ensure a properly populated .env file exists in the current working directory or adapt the command line (--env-file argument).