---
id: q24yqqry8hj3gkg5e2yr61b
title: 'TUB API'
desc: 'API endpoints exposed by TUB'
updated: 1746347870911
created: 1741353513639
---

## Endpoints

## Path `  GET  ` : /docs/tub/

#### Description

OpenAPI generated API documentation and testing (Python container)

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

---

## Path `  GET  ` : /batch/Asthma/{{sensor_id}}/{{timestamp}}

#### Description

Get batch name ( ``` metadata.batchTimestamp ``` ) from a timestamp & a sensor ID.

#### Usage

**Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored values.
* **`timestamp`**: **string**: Timestamp (ISO-8601).

#### Example

Request

```
https://<...>/batch/Asthma/fbb383cb-39cb-48c9-953e-2cda3df0291d/2021-11-30T15:47:41.124Z
```

Response

```json
{
    "batch_id":"20221031@151344U",
    "slice_id":0
}
```
---
## Path `  GET  ` : /readings/Asthma/{{sensor_id}}/{{timestamp}}

#### Description

Used to query the Time Series readings identified by sensor_id (including batch_id) and return the partial dataset in the selected format (CSV, TXT or several custom JSON schema). This was the initial endpoint before introduction of the stream capabilities.

#### Usage

**Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored values.
* **`timestamp`**: **string**: Timestamp (ISO-8601) to start query from.

**Query** parameters:

* *`batch_id`*: Required **string**: Batch identifier (```metadata.batchTimestamp```).
* *`slice_id`*: Optional **integer**: Reference to the Slice of the Batch.
* *`limit`*: Optional **integer**: Maximum number of readings to retrieve at once. Default is 1000.
* *`until`*: Optional **string**: Second boundary for time based queries provided as Timestamp (ISO-8601) string. Default is "" meaning: no upper boundary (i.e.: rely on *limit* only).
* *`format`*: Optional **string**: Output format selector, Default = "STD".
* *`separator`*: Optional **string**: List separator for CSV format. Default is the comma ", ". Used when *format*=CSV.

#### Example

Request

```
https://<...>/readings/Asthma/fbb383cb-39cb-48c9-953e-2cda3df0291d/2020-11-30T15:47:41.124Z?batch_id=20221031@151344U
```

Response

```json
[
    {"timestamp":"2021-11-30T15:47:41.124000","capacitancePf":632,"accX":0,"accY":-4,"accZ":-1,"gyrX":63,"gyrY":-1,"gyrZ":8},
    {"timestamp":"2021-11-30T15:47:41.125000","capacitancePf":631,"accX":0,"accY":-4,"accZ":-1,"gyrX":63,"gyrY":-1,"gyrZ":8},
    {"timestamp":"2021-11-30T15:47:41.126000","capacitancePf":632,"accX":0,"accY":-3,"accZ":-1,"gyrX":63,"gyrY":-1,"gyrZ":8},
    {"timestamp":"2021-11-30T15:47:41.127000","capacitancePf":632,"accX":0,"accY":-3,"accZ":0,"gyrX":63,"gyrY":-1,"gyrZ":9},
    {"timestamp":"2021-11-30T15:47:41.128000","capacitancePf":632,"accX":0,"accY":-4,"accZ":0,"gyrX":63,"gyrY":-1,"gyrZ":8},
    {"timestamp":"2021-11-30T15:47:41.129000","capacitancePf":632,"accX":0,"accY":-4,"accZ":0,"gyrX":63,"gyrY":-1,"gyrZ":8},
    <...>
    {"timestamp":"2021-11-30T15:47:42.132000","capacitancePf":635,"accX":-1,"accY":-3,"accZ":1,"gyrX":63,"gyrY":-4,"gyrZ":13},
    {"timestamp":"2021-11-30T15:47:42.133000","capacitancePf":634,"accX":0,"accY":-3,"accZ":1,"gyrX":63,"gyrY":-4,"gyrZ":12},
    {"timestamp":"2021-11-30T15:47:42.134000","capacitancePf":635,"accX":0,"accY":-2,"accZ":1,"gyrX":63,"gyrY":-3,"gyrZ":13},
    {"timestamp":"2021-11-30T15:47:42.135000","capacitancePf":634,"accX":0,"accY":-1,"accZ":0,"gyrX":63,"gyrY":-3,"gyrZ":13},
    {"timestamp":"2021-11-30T15:47:42.136000","capacitancePf":635,"accX":0,"accY":-1,"accZ":0,"gyrX":63,"gyrY":-4,"gyrZ":12}
]
```

---

## Path `  GET  ` : /batch/Asthma/{{sensor_id}}/{{batch_id}}/details

#### Description

Used to retrieve the details of a batch identified by sensor_id, batch_id and a timestamp.
Timestamp is important to return the slice_id.

#### Usage

**Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored values.
* **`batch_id`**: **string**: Batch identifier (```metadata.batchTimestamp```).
<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
As these values are path parameters, they must be URL safe. In other words, spaces, colons, ... must be converted to %20, %3A, ... respectively.

**Query** parameters:
* *`timestamp`*: **string**: Timestamp (ISO-8601) to start query from.

**Return:** a JSON document with the details (api, UTC offset, displacement floor and ceil values).

#### Example

Request

```
https://<...>/batch/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U/details
```

Response

```json
{
    "details":
        {
            "ceil":1989,
            "floor":1474,
            "slice":1
        },
    "api":"1.0",
    "utcOffset":"metadata.utcOffset"
}
```

---

## Path `  GET  ` : /batch/(Asthma|respiration)/:sensor_id/:batch_id/stream🔐
<div style="padding: 4px 12px; border-left: 6px solid #f44336; ">
Authentication required
</div>
<div style="padding: 4px 12px; border-left: 6px solid rgb(0, 105, 0); ">
Authorization required:
</div>

> * [[Project: * :QueryRawData|arc.sec.jwt.scp#projectrespirationqueryrawdata]]
> * A valid 'short lived', tub generated JSON web token.


#### Description

Dumps the entire set of readings associated to a batch in streaming mode. The 
requester must obtain an _ephemeral token_, a short lived Json Web Token
generated by [[arc.com.tub.api]] and containing the list of batches that may
be accessed.
<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This API endpoint is served by the Rust version of the container: TUB.rs, routed by the API gateway container.

#### Usage

**Request Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored values
* **`batch_id`**: **string**: Batch identifier (```metadata.batchTimestamp```)

**Request Query** parameters:
* *`output_format`*: Optional **string**: Output type selector. The accepted values are:
    - **CSV** => Output is sent as comma separated value.
    - **STD** => *Default* output type, it is a JSON like dump of the dataset. Not very efficient, this format will be deprecated.
    - **STO** => Read data from DB and store it as a cache file. Only use for cache building.
    - **TOK** => Text stream containing arrays of tokens (numbers) for each reading. No header sent.
    - ~~HEX~~ => Binary output. For future usage, *not implemented yet*.
    - ~~ZLIB~~ => Binary with ZIP compression. For future usage, *not implemented yet*.
* *`compact_data`*: Optional **boolean**: Compact timestamp field.

 During processing of dataset with **compact_data**=1, one should see negative value as a milestone, a reference. Any positive value is relative to the last seen milestone. Every n readings, a new milestone is sent (negative value) to limit the loss in case of transmission error. Therefore, when **compact_data**=1, in order to rebuild the dataset, when reading a milestone (negative timestamp), one should store the absolute value. Then the timestamp of the following values must be added to the stored milestone, and so forth until a new negative value is found. Conveniently, when **compact_data**=0, the same algorithm can be safely used, should the initial value of the last milestone be set to zero before starting processing (this way any relative timestamp compared to 0 becomes "absolute").
* *`timestamp_from`*: Optional **integer** : The UNIX timestamp in milliseconds (i.e.: how many 1000<sup>th</sup> of a seconds elapsed since January 1<sup>st</sup> 1970 UTC) to start retrieving readings from (inclusive). The default is 0, that is 1970-01-01 00:00:00.
* *`timestamp_to`*: Optional **integer** : The UNIX timestamp in milliseconds (i.e.: how many 1000<sup>th</sup> of a seconds elapsed since January 1<sup>st</sup> 1970 UTC) of the latest reading to retrieve (exclusive). The default and maximum is 2<sup>32</sup>-1 or 2147483647 (Tue Jan 19 2038 03:14:07 UTC).
* *`limit`*: Optional **integer** : How many readings to retrieve from the database, starting from *timestamp_from*.

 **Note**: the combination of *limit* and *timestamp_to* is not implemented and results *limit* parameter only being taken into account.

**Response**: a text stream (mime type depending on *output_format* parameter).

#### Example #1: CSV output with compact_data

Request

```url
https://<...>/batch/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U/stream?output_format=CSV&compact_data=1
```

Response
returns a CSV file starting with this content:

```c
1669618806347,1670,0,0,0,0,0,0,196,0.0
1669618806357,1670,0,43,126,3,-11,14,196,133.13
1669618806367,1670,60,24,74,-15,14,-2,196,98.24
1669618806377,1670,48,17,44,-62,30,-3,196,67.29
1669618806387,1670,50,9,24,-83,27,-4,196,56.18
1669618806397,1670,62,9,9,-60,9,-4,196,63.29
1669618806407,1670,45,4,22,-24,-9,-11,196,50.24
1669618806417,1669,76,24,19,-8,-14,-16,195,81.93
1669618806427,1670,65,21,27,-1,-4,-10,196,73.45
1669618806437,1670,58,15,22,1,5,-5,196,63.82
1669618806457,1669,58,8,21,5,-1,-4,195,62.2
1669618806467,1669,57,9,23,8,-5,-5,195,62.12
...
1669636952137,1640,46,40,5,-1,9,-15,166,61.16
1669636952147,1639,46,40,5,-1,9,-14,165,61.16
```

#### Example #2: CSV output

Request

```url
https://<...>/batch/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U/stream?output_format=TOK&compact_data=0
```

Response
returns a text stream containing an array of arrays. Please note that no surrounding curly braces (i.e.: { and }) are part of the stream.

```c
[
	[1669618806347,1670,0,0,0,0,0,0,196,0.0],
	[1669618806357,1670,0,43,126,3,-11,14,196,133.13],
	[1669618806367,1670,60,24,74,-15,14,-2,196,98.24],
	[1669618806377,1670,48,17,44,-62,30,-3,196,67.29],
	[1669618806387,1670,50,9,24,-83,27,-4,196,56.18],
	[1669618806397,1670,62,9,9,-60,9,-4,196,63.29],
	[1669618806407,1670,45,4,22,-24,-9,-11,196,50.24],
	[1669618806417,1669,76,24,19,-8,-14,-16,195,81.93],
	[1669618806427,1670,65,21,27,-1,-4,-10,196,73.45],
	[1669618806437,1670,58,15,22,1,5,-5,196,63.82],
	[1669618806457,1669,58,8,21,5,-1,-4,195,62.2],
	[1669618806467,1669,57,9,23,8,-5,-5,195,62.12],
	<...>
	[1669636952137,1640,46,40,5,-1,9,-15,166,61.16],
	[1669636952147,1639,46,40,5,-1,9,-14,165,61.16]
]
```

#### Example #3: Token output with compact_data

Request

```url
https://<...>/batch/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U/stream?output_format=TOK&compact_data=1
```

Response
returns a text stream containing an array of arrays with compacted timestamps (see **compact_data** query parameter for details). This is the most compact data format. Please note that no surrounding curly braces (i.e.: { and }) are part of the stream.

```c
[
	[-1669618806347,1670,0,0,0,0,0,0,196,0.0],
	[10,1670,0,43,126,3,-11,14,196,133.13],
	[20,1670,60,24,74,-15,14,-2,196,98.24],
	[30,1670,48,17,44,-62,30,-3,196,67.29],
	[40,1670,50,9,24,-83,27,-4,196,56.18],
	[50,1670,62,9,9,-60,9,-4,196,63.29],
	[60,1670,45,4,22,-24,-9,-11,196,50.24],
	[70,1669,76,24,19,-8,-14,-16,195,81.93],
	[80,1670,65,21,27,-1,-4,-10,196,73.45],
	[90,1670,58,15,22,1,5,-5,196,63.82],
	[110,1669,58,8,21,5,-1,-4,195,62.2],
	[120,1669,57,9,23,8,-5,-5,195,62.12],
	<...>
	[509650,1640,46,40,5,-1,9,-15,166,61.16],
	[509660,1639,46,40,5,-1,9,-14,165,61.16]
]
```

#### Example 4: Token output

Request

```
https://<...>/batch/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U/stream?output_format=TOK&compact_data=0
```

Response

```c
[
    [1669618806347,1670,0,0,0,0,0,0,196,0.0],
    [1669618806357,1670,0,43,126,3,-11,14,196,133.13],
    [1669618806367,1670,60,24,74,-15,14,-2,196,98.24],
    [1669618806377,1670,48,17,44,-62,30,-3,196,67.29],
    [1669618806387,1670,50,9,24,-83,27,-4,196,56.18],
    [1669618806397,1670,62,9,9,-60,9,-4,196,63.29],
    [1669618806407,1670,45,4,22,-24,-9,-11,196,50.24],
    [1669618806417,1669,76,24,19,-8,-14,-16,195,81.93],
    [1669618806427,1670,65,21,27,-1,-4,-10,196,73.45],
    [1669618806437,1670,58,15,22,1,5,-5,196,63.82],
    [1669618806457,1669,58,8,21,5,-1,-4,195,62.2],
    [1669618806467,1669,57,9,23,8,-5,-5,195,62.12],
    [1669618806487,1668,55,9,23,7,-8,-4,194,60.29],
    [1669618806497,1668,56,11,22,5,-7,-4,194,61.16],
    [1669618806507,1667,57,10,21,2,-5,-2,193,61.56],
    [1669618806517,1667,56,10,21,2,-2,1,193,60.63],
    [1669618806527,1667,59,7,22,-1,5,2,193,63.35],
    [1669618806537,1667,56,9,25,-3,5,1,193,61.98],
    <...>
    [1669636952137,1640,46,40,5,-1,9,-15,166,61.16],
    [1669636952147,1639,46,40,5,-1,9,-14,165,61.16]
]
```

#### Example 5: Standard output

Request

```
https://<...>/batch/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U/stream?output_format=STD
```

---

## Path ```  GET  ``` : /labels/Asthma/{{sensor_id}}/{{batch_id}} 🔐

<div style="padding: 4px 12px; border-left: 6px solid #f44336; ">
Authentication required
</div>


#### Description

Get labels associated to a batch

#### Usage

**Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored labels for.
* **`batch_id`**: **string**: Batch identifier (```metadata.batchTimestamp```).

**Query** parameters:

*nihil*

#### Example

Request
```
https://<...>/labels/Asthma/e8dd8004-5c16-4fc6-aa61-f06a9001b472/20221128@070000U
```
Response

*user must be authenticated to access this resource*

## Path `  POST  `: /token/tub 🔐

<div style="padding: 4px 12px; border-left: 6px solid #f44336; ">
Authentication required
</div>
<div style="padding: 4px 12px; border-left: 6px solid rgb(0, 105, 0); ">
Authorization required:
</div>

> * [[Project: * :QueryRawData|arc.sec.jwt.scp#projectrespirationqueryrawdata]]

#### Description
Generate a short lived Json Web Token for accessing raw data from [[arc.com.tub]].
The Json Web Token contains the list of batches the user is authorized to access.

#### Usage

**Request Headers** 
- Authorization: (Bearer with user's jwt_jti)  

**Request Path** parameters: None  
**Request Body** JSON (FormData): None

**Response**:
Body: Text  
When the provided jwt_jti is valid and found in cache, the body contains the
 short lived JWT with the scp attribute holding the array of strings of 
 sensor_id + batch_id the user has access to.
```
tub_short_lived_jwt

```

