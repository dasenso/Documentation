---
id: smby26ar6ll0cnlcunbxyvw
title: TUB .env file
desc: ''
updated: 1754130743770
created: 1754127255090
---


````bash
RUST_LOG=DEBUG,hickory_resolver=info,hickory_proto=info,rustls=info
LISTENER_PORT=8086

## --Container config emulation

MONGODB_DB_TIMEOUT=5000
BAINISHA_PROJECT_NAME=Asthma
BAINISHA_API_LEVEL=0.9

MONGODB_CONN_STR1=mongodb+srv://cluster0.r4lzwve.mongodb.net/bainisha-db?authSource=%24external&authMechanism=MONGODB-X509&tls=true&tlsCertificateKeyFile=/creds/X509-cert-TUB-1.pem
MONGODB_DB_NAME1=bainisha-db
MONGODB_COL_NAME1=MED01n

MONGODB_CONN_STR2=mongodb+srv://cluster0.r4lzwve.mongodb.net/?authMechanism=MONGODB-X509&authSource=%24external&tls=true&tlsCertificateKeyFile=creds/X509-cert-TUB-2.pem
MONGODB_DB_NAME2=bainisha-db
MONGODB_COL_NAME2=hubs

MONGODB_IDX_1=cpdSensorBatchTime

JWT_ALGORITHM=ES256
JWS_PUBLIC_KEY_FILE=/keys/jwt-key.pub

## This is set by Env / Secret
# ICA_CONFIG=creds/tub-id.json
# ICA_ENDPOINT=http://api-lub:8099/token

TUB_JWT_ALGORITHM=HS256
## This is set by Secret
# TUB_JWS_SECRET=top_secret_key e.g. MX4Q7UIDIPHUR2ZAYYPHJ9L6I9W79887
COMPACTING_FACTOR=55000
CHUNK_SIZE=110000

TUB_USE_CACHE=true

````

