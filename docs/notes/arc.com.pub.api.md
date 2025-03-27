---
id: 2e3imqfg0khuzeaxbiiw8r5
title: 'PUB API'
desc: 'API exposed by PUB'
updated: 1741534153263
created: 1741533720136
---

## Endpoints

## Path ``` GET ``` : /docs/pub/

#### Description

OpenAPI generated API documentation and testing.

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

---

## Path ``` POST ``` : /readings

#### Description

Upload batch of measure readings via message queue.

#### Usage

**Path** parameters:
nihil

#### Example

Request

```
https://.../readings
```

Response

HTTP Status 201 on success with content TEXT: "OK".  

---
