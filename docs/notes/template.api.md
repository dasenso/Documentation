---
id: w0msoljyd70d0kmii9z4zzd
title: '{{ COMP }} API'
desc: 'API exposed by {{ COMP }}'
updated: 1741531496231
created: 1741461515405
---

## Endpoints

## Path ``` GET ``` : /docs/<?>ub/

#### Description

OpenAPI generated API documentation and testing.

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

---

## Path ``` GET ``` : /path/path/{{param_1}}/{{param_2}}

#### Description

Description of the call

#### Usage

**Path** parameters:
* **`param_1`**: **string**: parameter description.
* **`param_2`**: **string**: parameter description.

#### Example

Request

```
https://...
```

Response

```json
{
    "name1":"value2",
    "name2":32
}
```
---
## Path ``` GET ``` : /readings/Asthma/{{sensor_id}}/{{timestamp}}

#### Description

Used to query the Time Series readings identified by sensor_id (including batch_id) and return the partial dataset in the selected format (CSV, TXT or several custom JSON schema). This was the initial endpoint before introduction of the stream capabilities.

#### Usage

**Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored values.
* **`timestamp`**: **string**: Timestamp (ISO-8601) to start query from.

**Query** parameters:

* *`param1`*: Required **string**: parameter_description.
* *`slice_id`*: Optional **integer**: parameter_description.
* *`limit`*: Optional **integer**: parameter_description.
* *`until`*: Optional **string**: Second boundary for time based queries provided as Timestamp (ISO-8601) string. Default is "" meaning: no upper boundary (i.e.: rely on *limit* only).
* *`format`*: Optional **string**: Output format selector, Default = "STD".
* *`separator`*: Optional **string**: List separator for CSV format. Default is the comma ", ". Used when *format*=CSV.

#### Example

Request

```
https://
```

Response

```json
[
    
]
```
