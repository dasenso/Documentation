---
id: cp0vzerqwm4jxgy9w6mlvww
title: AUB .env file
desc: ''
updated: 1754061525168
created: 1754061525168
---
```bash

RUST_LOG=DEBUG,hickory_resolver=info,hickory_proto=info,rustls=info
LISTENER_PORT=8100

MONGODB_DB_TIMEOUT=5000
MONGODB_CONN_STR=mongodb+srv://cluster0.r4lzwve.mongodb.net/?authMechanism=MONGODB-X509&authSource=%24external&tls=true&tlsCertificateKeyFile=/creds/X509-cert-AUB-1.pem
MONGODB_DB_NAME=Audit
MONGODB_COL_NAME=audit_entries
JWT_ALGORITHM=ES256
JWS_PUBLIC_KEY_FILE=/keys/jwt-key.pub
```