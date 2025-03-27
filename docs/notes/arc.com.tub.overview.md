---
id: ot8ul42fw8094hy422f5tgo
title: TUB Overview
desc: ''
updated: 1741355450726
created: 1741355046933
---


| Characteristic | Description                                                                                                                                                                                                                                                                                               |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Type           | Container (Python/Rust)                                                                                                                                                                                                                                                                                   |
| Language       | Python / Rust                                                                                                                                                                                                                                                                                             |
| Description    | To control access to DB, **TUB** is the preferred component for executing queries, translating the result to JSON format. The requests are done through GET method and support limiting results sets (e.g.: limit by number of readings returned, readings between two timestamps, ...) |
| Connectivity   | Database                                                                                                                                                                                                                                                                                                  |
| API Doc        | OpenAPI                                                                                                                                                                                                                                                                                                   |
| Remark         | The service is actually split in two containers during migration to Rust.                                                                                                                                                                                                                                 |