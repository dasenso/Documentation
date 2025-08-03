---
id: 4yu7afuh0scqpiliwayvsqj
title: TUB Pod deployment
desc: ''
updated: 1754140612204
created: 1754126520533
---


## Pod creation
### Create POD object for TUB

```powershell
podman pod create --name TUB --hostname api-tub-svc --network backend_net
```

### Create the TUB container


```powershell
podman create --pod TUB `
--name "TUB.rs" `
--network-alias=api-tub.rs `
--network-alias=api-tub `
--env-file "./tub.env" `
--secret creds-tub-1,target=/creds/X509-cert-TUB-1.pem `
--secret creds-tub-2,target=/creds/X509-cert-TUB-2.pem `
--secret creds-tub-3,target=/creds/tub-id.json `
--secret creds-tub-4,type=env,target=TUB_JWS_SECRET `
--secret jwt.key.pub,target=/keys/jwt-key.pub `
--env ICA_CONFIG=creds/tub-id.json `
--env ICA_ENDPOINT=http://api-lub:8099/token `
--volume /storage/tub/datafile:/storage/datafile `
--volume /storage/tub/index:/storage/index `
--network backend_net `
--publish 8086:8086 `
api-streamer.rs:latest
```
> **Note:**  
  Ensure a properly populated .env file exists in the current working directory or adapt the command line (--env-file argument).

----

## Prerequisites
![[dep.pod.pre.tub]]