---
id: alwlfevx9dflbgysdf0p37n
title: LUB Overview
desc: Overview
updated: 1741440099050
created: 1741355516940
---

| Characteristic | Description                                                                                                                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Type           | Container                                                                                                                                                                                                      |
| Language       | Rust                                                                                                                                                                                                         |
| Description    | The authentication of the user through the login page leads to generation of _JWT_. This token is later used by other containers (e.g.: **[[arc.com.hub]]** or **[[arc.com.tub]]**) for authorising access to data in the application. |
| Connectivity   | Database                                                                                                                                                                                                       |
| API Doc        | OpenAPI                                                                                                                                                                                                        |
| Remark         | The asymmetric keys pair can be generated with the command   ```ssh-keygen -f <OUTPUT_FILE_NAME> -t ecdsa -C "JWT Asymmetric Encryption Key" -N "" -m PKCS8```                                                                                                                                             |