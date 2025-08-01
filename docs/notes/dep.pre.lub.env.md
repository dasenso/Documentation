---
id: 0eerbelrwseka0j4fgxrf2m
title: LUB .env file
desc: ''
updated: 1754058718588
created: 1754058718588
---
```bash
RUST_LOG=DEBUG,hickory_resolver=info,hickory_proto=info,rustls=info
LISTENER_PORT=8080

MONGODB_DB_TIMEOUT=5000
MONGODB_CONN_STR=mongodb+srv://cluster0.r4lzwve.mongodb.net/?authMechanism=MONGODB-X509&authSource=%24external&tls=true&tlsCertificateKeyFile=/creds/X509-cert-LUB-1.pem
MONGODB_DB_NAME=Directory
MONGODB_COL_NAME=persons
JWT_DURATION=3600
REFRESH_MULT_FACT=8
JWT_ALGORITHM=ES256
JWS_PRIVATE_KEY_PASS=
JWS_PRIVATE_KEY_FILE=/keys/jwt-key
JWS_PUBLIC_KEY_FILE=/keys/jwt-key.pub
CUB_CONN_STR=redis://api-cub:6379
AUB_HOST=api-aub
AUB_PORT=80
```