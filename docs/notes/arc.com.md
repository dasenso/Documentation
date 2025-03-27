---
id: fx0kbf9uc5agsp7rshkovs4
title: Components
desc: List of components
updated: 1742038666218
created: 1720515987327
---
 The solution is build with the _microservices_ architecture in mind. The composing _microservices_ are mainly provided via containers interacting behind a _Reverse Proxy_ acting as an _API Gateway_ (see [[arc.com.rub]] description).

 The _Database_ service is assured by a _MongoDB_ instance holding several _Collections_ (normal collections as well as _Time Series_ collections for storing readings coming from the sensors).

 The flow estimation trending to huge amount of data collected at high rate, a queuing system has been inserted between the data collection and its insertion into the destination _Time Series_. This choice allowing controlling insertion rate (by horizontally scaling [[arc.com.sub]]) while allowing maintenance windows with limited reading capabilities but without impacting data insertion (but delayed) from the clients perspective
[[arc.com.aub#definition]]

 


 | Endpoints | Acronyms Definitions |
 | --------| --------|
 | ![[arc.com.index]] | ![[arc.com.acronyms]] | 



![[arc.com.relation]]

```mermaid
sequenceDiagram
    Client->>LUB: POST Username + token
    LUB-->>LUB:Validate credentials;
    LUB->>CUB: Store JWT
    LUB-->>Client: JWT JTI;
    Client->>HUB: Request page (JTI)
    HUB-->>LUB: JTI
    LUB-->>CUB: Get JWT from JTI
    CUB-->>LUB: JWT
    LUB-->>LUB:Validate JWT;
    LUB-->>HUB: Auth
    HUB->>Client: Content
```
> # *AUB*

![[arc.com.aub]]

> # *CUB*

![[arc.com.cub]]

> # *EUB*

![[arc.com.eub]]

> # *HUB*

![[arc.com.hub]]

> # *LUB*

![[arc.com.lub]]

> # *PUB*

![[arc.com.pub]]

> # *RUB*

![[arc.com.rub]]

> # *SUB*  

![[arc.com.sub]]
  
> # *TUB*

![[arc.com.tub]]