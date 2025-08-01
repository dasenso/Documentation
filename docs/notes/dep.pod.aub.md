---
id: ctpax239gbzde8l1joay0zh
title: AUB Pod deployment
desc: ''
updated: 1754060980216
created: 1754060980216
---
## Prerequisites
![[dep.pod.pre.aub]]

## Pod creation
### Create POD object for AUB

```powershell
podman pod create --name AUB --hostname api-aub --network backend_net
```

### Create the AUB container


```powershell
podman create --name "AUB-RS" --pod AUB --env-file "aub.env"  --secret creds-aub-1,target=/creds/X509-cert-AUB-1.pem --secret jwt.key.pub,target=/keys/jwt-key.pub  --network backend_net --publish 8100:8100 api-audit:latest
```
> **Note:**  
  Ensure a properly populated .env file exists in the current working directory or adapt the command line (--env-file argument).