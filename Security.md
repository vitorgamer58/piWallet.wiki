# Overview

===

## Assets

Before we talk about how we are securing our data, we need to mention what we are securing. There are a few major assets we need to protect:

1. Cryptocoins
2. User database including passwords
3. Transaction history

## Attack vectors

There are a few main categories of attack vectors:

1. Attack on the users (malware, phishing, MITM attacks)
2. Attack through the web application (SQLi, RCE, XSS)
3. Attack through the admin interface (openssh vulnerabilities, default passwords, etc.)
4. Attack through the hosting provider (if on a VPS)
6. Attack through an administrator's work machine (malware, etc.)

In this document we are concerned with number 1 and 2 only. The rest is up to whoever is deploying the application and defenses will vary depending on specific circumstances.

# Defending the user (attack vector 1)

## Password policy

We have a strong password policy and we encourage users to use a password manager to store their password instead of using an easy to remember password. We have no limit to the length or complexity of passwords.

## Two factor auth

Two factor auth is done using Goole authenticator (TOTP) for now. 

## HTTPS
We use HTTPS, which prevents MITM attacks and prevents information transferred over the network from being intercepted by the network


![](https://i0.wp.com/monitorarrede.com.br/wp-content/uploads/2018/04/https-01-min-1.png?ssl=1)


We support and encourage perfect forward secrecy and elliptic curve based cipher-suites.

# Defending the servers (attack vector 2)



## Attacking the user database (assets 2 and 3)

### Layer 1 - remote code execution / SQL injection

We have no way to prevent developers from concatenating unsafe strings into SQL statements, but our standard way of constructing SQL queries makes that very difficult. The probability of having a SQL injection vulnerability is negligible.


### Layer 2 - root on the frontend server

Some attacks on postgres/MySql may require root privileges on the frontend machine in order to craft raw packets. This is why this layer may or may not be required.

Regular linux system permissions should prevent an attacker from gaining root after they've exploited the frontend. It's up to the system administrator to make sure this is hard.

We expect this to be hard to do, but you never know... 

### User and Passwords database

Users and Passwords are saved in database, encrypted with [MD5](https://en.wikipedia.org/wiki/MD5).
![PHPMYADMIN Database Users](https://raw.githubusercontent.com/vitorgamer58/vitorgamer58-images/aaceabb6f7d326184c4aeb5b9bde183a79a2ca69/Screenshot_141.png)


## Attacks on *coind (asset 1)

Cryptocoin wallets only ever connect out to the Internet and should be firewalled off from receiving any incoming connections. As an extra layer of precaution, the administrator could specify a small list of nodes that their wallets are allowed to connect out to. This minimizes the exposure in case of a catastrophic bug being found in a coin's software.

The coind must be on the machine with the parameters configured to receive RPC calls only from the local machine (127.0.0.1) and a firewall must be configured to prevent any entry into the rpc port of the wallet

# Admin interface

For greater security it is recommended that ssh access on the VPS or dedicated server be done using SSH Keys to make it difficult to attempt to break the root password by means of a brute force.