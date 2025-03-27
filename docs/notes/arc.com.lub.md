---
id: 2eqj69rjz2j2w3fvskczv83
title: Login Unit Block
desc: LUB
updated: 1741440128646
created: 1720516092902
tags: LUB, Rust, Auth
---

# Definition

: **Login Unit Block** is able to generate _Json Web Token (JWT)_ upon user authentication. It is also responsible for validating _JWT_ (e.g.: signature or expiration), reducing the number of components requiring access to JWT encryption material. This component is authoritative for JWT signing; as such it has access to the *Private Key* used in JWS (**ES256** / **ECDSA**). The other components, using the corresponding *Public Key* are able to verify JWT signed by **LUB** without exposing the *Private Key* (potentially extending JWT validation outside of platform / by third party).

# Characteristics
: here are the container's characteristics:
![[arc.com.lub.overview]]
# API Definition
![[arc.com.lub.api]]

---