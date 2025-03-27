---
id: hlftqitg08xly6whbf4t3fr
title: Components Relation
desc: 'Draw of the components relationships'
updated: 1742037762835
created: 1741518448489
---
```mermaid
graph TD;
    DEV1[Device];
    DEV2[Device];
    CLI1[Client - web];
    CLI2[Client - web];
    CLI3[Client - app];
    CLI4[Client - app];
    AUB{{<b>AUB</b><br/><i>Audit Unit Block</i>}}:::auditing;
    CUB{{<b>CUB</b><br/><i>Cache Unit Block</i><BR/>-Redis Stack-}}:::redis_db;
    EUB{{<b>EUB</b><br/><i>Editor Unit Block</i>}};
    HUB{{<b>HUB</b><br/><i>Head Unit Block</i>}};
    LUB{{<b>LUB</b><br/><i>Login Unit Block</i>}};
    PUB{{<b>PUB</b><br/><i>Publisher Unit Block</i>}};
    RUB{{<b>RUB</b><br/><i>Router Unit Block</i>}};
    SUB{{<b>SUB</b><br/><i>Subscriber Unit Block</i>}};
    TUB{{<b>TUB</b><br/><i>Transmitter Unit Block</i>}};
    OUB{{<b>OUB</b><br/>Observability<br/>Unit Block<BR/>-OpenTelemetry-}}:::observability;
    FS0[(<b>Readings Data File</b><br/><i>File System</i>)]:::datafile_db;
    DB0[(<b>Directory Database</b><br/><i>MongoDB</i>)]:::mongodb_db;
    DB1[(<b>Readings Database</b><br/><i>MongoDB</i>)]:::mongodb_db;
    DB2[(<b>Labels Database</b><br/><i>MongoDB</i>)]:::mongodb_db;
    DB3[(<b>Audit Database</b><br/><i>MongoDB</i>)]:::mongodb_db;
    MQ((<b>Message Queueing</b><br/><i>RabbitMQ</i>)):::rabbitmq_db;
    COL[(Collector<BR/>Storage)];

    DEV1-..-PUB
    DEV2-..-PUB
    CLI1-..-RUB;
    CLI2-..-RUB;
    CLI3-..-RUB;
    CLI4-..-RUB;
    RUB --> LUB --> TUB;
    RUB --> TUB;
    RUB --> HUB;
    RUB ----> EUB;
    SUB === DB1;
    AUB & LUB & EUB & HUB & TUB -.- telemetry -..- OUB;
    LUB & EUB & HUB & TUB-.- audit -...->AUB;

    subgraph data_injection [Data Injection];
    PUB-->MQ-.->SUB;
    FS0 === TUB;
    SUB === FS0;
    DB1 === TUB;
    end;

    subgraph auth_auth [Authentication and Authorisation];
    CUB === LUB;
    DB0 === LUB;
    end;

    subgraph user_interface [UI and enhancement];
    DB2 === EUB;
    HUB === DB2;
    end;


    subgraph Auditing;
    AUB === DB3;
    end

    subgraph Observability;
    OUB === COL;
    end

    classDef mongodb_db color:#afa,stroke:#0F0,stroke-width:4px,fill:#050;
    classDef datafile_db color:#aaf,stroke:#55F,stroke-width:4px,fill:#003;
    classDef rabbitmq_db fill:#a63;
    classDef redis_db color:#D55,fill:#200;
    classDef auditing stroke:#d66,stroke-width:2px,color:#88a,stroke-dasharray: 15 5;
    classDef observability stroke:#66d,stroke-width:10px,color:#555,stroke-dasharray: 12 5;
```