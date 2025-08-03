---
id: t71odtclligta4p5bavaokx
title: _Prerequisites
desc: This section list prerequisites to deployment of a component
updated: 1754126900139
created: 1754035131658
---
## Create network

```powershell
podman network create backend_net
```

## Prepare storage area

> **Podman machine shell:**  
  From the Podman machine (i.e.: execute `podman machine ssh --username user` to acquire the session):

```bash
mkdir /storage
sudo chown user:root /storage
```