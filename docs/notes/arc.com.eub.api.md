---
id: c6dhv1oq1lg57kl7tbns6of
title: 'EUB API'
desc: 'API exposed by EUB'
updated: 1742035973785
created: 1741465471856
---

## Endpoints

## Path ``` GET ``` : /docs/eub/

#### Description

OpenAPI generated API documentation and testing.

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

---

## Path ``` POST ``` : /labels/{PROJ_NAME}/{{sensor_id}}

#### Description

Set the labels associated to a batch

#### Usage

**Path** parameters:
* **`PROJ_NAME`**: **string**: The name of the project the dataset is coming from, e.g.: Asthma, respiration,...
* **`sensor_id`**: **string**: Hardware sensor identification number, url safe.

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
While PROJ_NAME is listed above, it is technically not a path argument; it is a parameter set in the container's environment variable and therefore immutable for the instance of the container.

#### Example

Request

```
https://.../respiration/1234%205678%2090
```
with body

```json
{
    //integer: Timestamp associated to this label, in milliseconds
    "timeStamp": 1741530778831 
    //String: Few words summary displayed in graph
    "summary": "Label summary"
    //String: Full label content to store in DB
    "label": "The label to store in the database"
}
```

Response

HTTP Status Code 201 on success

