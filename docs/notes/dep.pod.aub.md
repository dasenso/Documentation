---
id: ctpax239gbzde8l1joay0zh
title: AUB Pod deployment
desc: ''
updated: 1754126876535
created: 1754060980216
---

## Pod creation
### Create POD object for AUB

```powershell
podman pod create --name AUB --hostname api-aub-svc --network backend_net
```

### Create the AUB container


```powershell
podman create --pod AUB `
--name "AUB.rs" `
--network-alias=api-aub.rs `
--network-alias=api-aub `
--env-file "aub.env"  `
--secret creds-aub-1,target=/creds/X509-cert-AUB-1.pem `
--secret jwt.key.pub,target=/keys/jwt-key.pub  `
--network backend_net `
--publish 8100:8100 `
api-audit.rs:latest
```
> **Note:**  
  Ensure a properly populated .env file exists in the current working directory or adapt the command line (--env-file argument).

----

  ## Prerequisites
![[dep.pod.pre.aub]]