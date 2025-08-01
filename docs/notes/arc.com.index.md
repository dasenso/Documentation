---
id: l38hqiuwu8auw244ztl7s76
title: API Endpoints Index
desc: ''
updated: 1746282760638
created: 1742037779765
---

| Endpoint                              | Method | Served by               | Summary                                                                    |
|---------------------------------------|--------|-------------------------|----------------------------------------------------------------------------|
| /                                     | GET    | [[arc.com.lub.api]]     | Default entry point                                                        |
| /about/                               | GET    | [[arc.com.hub.api]]     | About page for the UI                                                      |
| /batch/Asthma/<...>/<...>             | GET    | [[arc.com.tub.api]]     | Get a set of readings (batch) from a sensor                                |
| /batch/Asthma/<...>/<...>/details     | GET    | [[arc.com.tub.api]]     | Get details of a batch of readings                                         |
| /batch/Asthma/<...>/<...>/stream      | GET    | [[arc.com.tub.api]] (R) | Retrieve the readings from a sensor as an HTTP stream                      |
| /batch/respiration/<...>/<...>/stream | GET    | [[arc.com.tub.api]] (R) | Retrieve the readings from a sensor as an HTTP stream                      |
| /labels/Asthma/<...>                  | POST   | [[arc.com.eub.api]]     | Add an analyst comment to a batch of readings                              |
| /labels/Asthma/<...>/<...>            | GET    | [[arc.com.tub.api]]     | Retrieve the comments associated with a batch                              |
| /isUserActive                         | POST   | [[arc.com.lub.api]]     | Check if a user account is marked as (in)active in the DB                  |
| /plugins                              | GET    | [[arc.com.hub.api]]     | Serve static JS plugins (e.g.: chart.js)                                   |
| /private                              | GET    | [[arc.com.hub.api]]     | Enter the protected resources after authentication                         |
| /readings                             | POST   | [[arc.com.tub.api]]     | Push readings to the platform (upload)                                     |
| /readings/Asthma/<...>/<...>          | GET    | [[arc.com.tub.api]]     | Retrieve the readings                                                      |
| /readings/respiration/<...>/<...>     | GET    | [[arc.com.tub.api]]     | Retrieve the readings                                                      |
| /scripts                              | GET    | [[arc.com.hub.api]]     | Serve static scripts                                                       |
| /session/                             | GET    | [[arc.com.lub.api]]     | Get info about user' session                                               |
| /static                               | GET    | [[arc.com.hub.api]]     | Serve static resources (files)                                             |
| /style                                | GET    | [[arc.com.hub.api]]     | Serve static CSS resources                                                 |
| /style/login.css                      | GET    | [[arc.com.lub.api]]     | Serve CSS for the login page                                               |
| /token                                | POST   | [[arc.com.lub.api]]     | Authentication entry point                                                 |
| /token/transcript                     | POST   | [[arc.com.lub.api]]     | Retrieve a token from the cache and return the corresponding JWT           |
| /token/tub                            | POST   | [[arc.com.tub.api]]     | Generate short lived JWT for accessing resources served by [[arc.com.tub]] |
| /userDetails/<...>                    | GET    | [[arc.com.lub.api]]     | Get details about a user account (admin)                                   |
| /users/me/                            | GET    | [[arc.com.hub.api]]     | Get details about logged in user                                           |
| /users/me/items/                      | GET    | [[arc.com.hub.api]]     | Batch, labels,... that are in scope for the logged in user                 |