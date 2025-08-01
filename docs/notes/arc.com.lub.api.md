---
id: pghxzw69drjxjp1z2vjslmh
title: LUB API
desc: API exposed by LUB
updated: 1746295104017
created: 1741353380243
---
# API

## Endpoints

## Path `  GET  ` : /docs/lub/

#### Description

OpenAPI generated API documentation and testing

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

## Path `  POST  ` : /token
#### Description

Authenticate from credentials
#### Usage

**Path** parameters: None  
**Body** JSON (FormData)
```Json
{
    "username": "user id",
    "password": "TOTP token"
}
```
## Path `  POST  ` : /token/transcript🔐

<div style="padding: 4px 12px; border-left: 6px solid #f44336; ">
Authentication required
</div>
<div style="padding: 4px 12px; border-left: 6px solid rgb(0, 105, 0); ">
Authorization required:
</div>

> * [[System:Infra:Token:Transcript|arc.sec.jwt.scp#systeminfratokentranscript]]

#### Description

To retrieve a token from the cache and return the corresponding JWT. This API endpoint is used by 
 backend components to get the JWT associated to an authenticated user. The requester (the backend
  component) should itself own a valid JWT granting access to the information by holding the 
  **System:Infra:Token:Transcript**  scp. Reserved for technical user for backend communication.

#### Usage

**Request Headers** 
- Authorization: (Bearer with technical user's jwt_jti)  

**Request Path** parameters: None  
**Request Body** JSON (FormData): 
```JSON
{
    "token": the_user's_token
}
```

**Response**:
Body: Text
when the provided, forwarded jwt_jti is valid and found in cache, the body contains the associated JWT + \n + the id of the user.
```
jwt
user.id
```


## Path `  GET  ` : /session

### Description
No-op / Not implements

## Path `  GET  ` : /userDetails/me
### Description
Get the user account details from the Directory database for the currently connected user.
### Usage

### Example
Request

Response

## Path `  GET  ` : /userDetails/{user_id}
## Path `  GET  ` : /isUserActive/{user_id}



#### Description


#### Usage

**Path** parameters:
* **`sensor_id`**: **string**: Unique ID of the sensor to retrieve stored values.
* **`timestamp`**: **string**: Timestamp (ISO-8601).

#### Example

Request

```
https://194.146.38.62/batch/Asthma/fbb383cb-39cb-48c9-953e-2cda3df0291d/2021-11-30T15:47:41.124Z
```

Response

```json
{
    "batch_id":"20221031@151344U",
    "slice_id":0
}
```
