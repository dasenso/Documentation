---
id: vztydnysqlhru81o0hm5jdi
title: JSON Web Token Scopes
desc: 'List and usage of the different jwt scp claim used on the platform'
updated: 1744397533470
created: 1744097730324
---

JWT scp claim contains the list of allowed assets for the token's owner. These may be different, depending on the token provider and its usage.  
The following table lists the `scp` values one might find.

| scp                              | Used by                                           | Description                                                                                                              |
|----------------------------------|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Project:Respiration:QueryRawData | Users                                             | Allow querying the sensors' raw data for the *Respiration* project.                                                      |
| System:Administration:Admins     | Administrators                                    | Manage objects (Read/Write/Delete) on the platform, including user accounts or datasets.                                 |
| System:Administration:Users      | Super users                                       | Limited management tasks on user account objects (e.g.: unlock account, set password, ...)                               |
| System:Infra:Dataset:Analysis    | [[arc.com.dub]]                                   | Create, edit, amend or delete data analysis related to raw data readings.                                                |
| System:Infra:Dataset:Readings    | [[arc.com.sub]], [[arc.com.tub]], [[arc.com.dub]] | Inject and retrieve raw data.                                                                                            |
| System:Infra:Token:Transcript    | [[arc.com.tub]]                                   | Authenticated holder may request [[arc.com.lub]] translating the `jti` into the "full" `jwt` (stored in [[arc.com.cub]]) |



## Project:Respiration:QueryRawData           




## System:Administration:Users  

## System:Administration:Admins 

## System:Infra:Dataset:Readings

## System:Infra:Dataset:Analysis

## System:Infra:Token:Transcript
