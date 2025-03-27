---
id: g951zkpt8amw6f8bajka0ya
title: 'HUB API'
desc: 'API exposed by HUB'
updated: 1741533449859
created: 1741531446195
---

## Endpoints

## Path ``` GET ``` : /docs/hub/

#### Description

OpenAPI generated API documentation and testing.

#### Usage

N/A (Interactive SwaggerUI page)

<div style="padding: 4px 12px; border-left: 6px solid #2196F3; ">Note: </div>
This endpoint is not accessible from the Internet.

---

## Path ``` GET ``` : /about

#### Description

Simple about information.

#### Usage

**Path** parameters:
nihil

#### Example

Request

```
https://.../about
```

Response

---
## Path ``` GET ``` : /private

#### Description
Loads the chart page from www/protected/chart.html for authenticated and authorised user (oauth2_scheme).

#### Usage

**Path** parameters:
nihil

#### Example

Request

```
https://.../private
```

Response
HTML content

---


## Path ``` GET ``` : /users/me/items/

#### Description
For an authenticated user, find format and return all the Labels redacted as analyst.

#### Usage

**Path** parameters:
nihil

#### Example
Request

```
http://.../users/me/items
```

Response

Collection of Labels (JSON format).
---
## Path ``` GET ``` : /users/me/

#### Description

Echoing function returning user's data

#### Usage

**Path** parameters:
nihil

#### Example
Request

```
http://.../users/me
```

Response

User's first and last name.

---
