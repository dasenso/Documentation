---
id: 1l7cabcpggfqwrx0os0atuw
title: SUB Overview
desc: Overview
updated: 1741356856659
created: 1741356763197
---


| Characteristic | Description                                                                                                                                                                                                                                                                                        |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Type           | Container (Python)                                                                                                                                                                                                                                                                                 |
| Language       | Python                                                                                                                                                                                                                                                                                             |
| Description    | When _readings_ are enqueued, they get dequeued by **SUB** as a queue _Consumer_. This task can be done in parallel by several instances of **SUB** for faster processing. Messages picked from the queue are transformed into _Time Series_ entries in the allotted _Collection_ in the database. |
| Connectivity   | RabbitMQ, Database                                                                                                                                                                                                                                                                                 |
| API Doc        | N/A                                                                                                                                                                                                                                                                                                |
|                |                                                                                                                                                                                                                                                                                                    |