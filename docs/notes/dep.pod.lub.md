---
id: oiz8aj6v8xoar41o9os7x47
title: LUB Pod deployment
desc: ''
updated: 1754126838032
created: 1754038852461
---


## Pod creation
### Create POD object for LUB

```powershell
podman pod create --name LUB --hostname api-lub-svc --network backend_net
```
### Create the CUB `sidecar` container

```powershell
podman container create --pod LUB `
--name "CUB" `
--network backend_net `
--network-alias=api-cub `
redis/redis-stack-server:7.2.0-v15
```

### Create the LUB container


```powershell
podman create --pod LUB `
--name "LUB.rs" `
--network-alias=api-lub.rs `
--network-alias=api-lub `
--env-file "./lub.env" `
--secret creds-lub-1,target=/creds/X509-cert-LUB-1.pem `
--secret jwt.key.private,target=/keys/jwt-key `
--secret jwt.key.pub,target=/keys/jwt-key.pub `
--network backend_net `
--publish 8099:8099 `
api-login.rs:latest
```
> **Note:**  
  Ensure a properly populated .env file exists in the current working directory or adapt the command line (--env-file argument).

  ----

  ## Prerequisites
![[dep.pod.pre.lub]]