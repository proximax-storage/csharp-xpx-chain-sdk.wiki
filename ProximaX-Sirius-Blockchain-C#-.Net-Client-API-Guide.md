# ProximaX Sirius Blockchain C# .Net Client API Guide

This guide covers ProximaX Sirius Blockchain C# .Net client and it's public APIs.

The library is open source, developed on Github, and is licensed under the 

* Apache License Version 2.0

An API reference is available seperately

## ProximaX Sirius blockchain network

- Connecting to Sirius blockchain network

## Account
- Creating and opening an account
- Get AccountInfo for an account.
- Get AccountInfos for multiple accounts.
- Get confirmed transactions information.
- Get incoming transactions information.
- Get outgoing transactions information.
- Get unconfirmed transactions information.
- Get multisig account information.

## Namespace

- Get namespace information.
- Get namespaces an account owns.
- Get readable names for a set of namespaces.
- Get namespace info for a given array of addresses

## Mosaic

- Get mosaic information.
- Get mosaic information for an array of mosaics

## Transactions

- Get transaction information by transaction id or hash
- Get transaction information for a given array of transaction ids or hashes
- Get transaction status for transaction hash or id
- Get transaction statuses for a given array of transaction hashes or ids
- Create a transfer transaction
- Create a root namespace
- Create a subnamespace
- Create a mosaic definition transaction
- Create a mosaic supply change transaction
- Create a modify multisig account transaction
- Create an aggregate complete transaction
- Create an aggregate bonded transaction
- Create a cosignature transaction
- Create a lock funds transaction
- Create a secret lock transaction
- Create a secret proof transaction

## Network

- Get the current network type of the chain.

## Metadata 

- Get Metadata info for Address
- Get Metadata info for Mosaic
- Get Metadata info for Namespace

## WebSocket

 - Subscribe a block channel
 - Subscribe a confirmedAdded channel
 - Subscribe a unconfirmedAdded channel
 - Subscribe a unconfirmedRemoved channel
 - Subscribe a partialAdded channel
 - Subscribe a partialRemoved channel
 - Subscribe a cosignature channel
 - Subscribe a status channel



