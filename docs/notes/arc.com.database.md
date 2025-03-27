---
id: mhq0kf5a2w75ph0o7k77z3p
title: Database Service
desc: ''
updated: 1742037729143
created: 1720719585535
---
The _Database_ service is offered by one (more can be added if segregation at database or collection level is not sufficient) instance of _MongoDB_. The minimum version required for supporting the solution is MongoDB 5.0.5; the principal requirement being the _Time Series_ type of _Document Collection_.

The MongoDB Database contains the following _Document Collections_ to support the solution. More details can be found in the data model.

- **Persons**: contains _Documents_ representing trustees (i.e.: people) having access to or participating in injection or enrichment of data processes
- **Hubs**: contains _Documents_ linking sensor(s) readings with _Persons_, creating a hierarchical structure with a _Owner_, _Analysts_ (allowed to add _Labels_) and _Guests_ (with limited access). Each reading _Batch_ can be separately and independently selected by the _Owner_ for analysis and comment by _Analysts_ so that only a limited set of data is accessible for commenting.
- _Time Series_ collections: receiving the consumed enqueued readings from **SUB**. Currently **MED01** is one of such _Collection_, with more to come for other sectors (industry, finance, ...)