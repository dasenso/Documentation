---
id: llvss2qycrti98aa02z2ps6
title: 'AUB API'
desc: 'API exposed by AUB'
updated: 1741530086830
created: 1741528580171
---

## Endpoints

## Path ``` GET ``` : /docs/aub/

#### Description

OpenAPI generated API documentation and testing.

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

---

## Path ``` POST ``` : /audit

#### Description

Creates a new audit entry in the audit database.

#### Usage

**Path** parameters:
Nihil

#### Example

Request
POST to
```
https://.../audit
```
```json
{
    /// The meta field of a MongoDB TimeSeries
    "metafield": {
        /// The target pointed by the action
        "target": "String",
        /// The resource that originated the action
        "origin": "String",
    },
    /// The resource that was reporting the action to AUB
    "reporter": "String",
    /// What kind of action `origin` initiated "against" `target`
    "action": "String",
    /// The result of the action (e.g.: Success, Failure,...)
    "result": "String",
    /// Addition information that can enhance reporting (multiple lines)
    "infos":["String"]
}
```

Response


