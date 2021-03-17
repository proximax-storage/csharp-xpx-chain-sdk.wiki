Mosaics are part of what makes the Smart Asset System unique and flexible. They are fixed assets on the ProximaX Sirius blockchain that can represent a set of multiple identical things that do not change.

A mosaic could be a token, but it could also be a collection of more specialized assets such as reward points, shares of stock, signatures, status flags, votes or even other currencies.

## Getting mosaic information

```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var mosaicHex = "85BBEA6CC462B244";

// Creates a new mosaic
var mosaicId = new MosaicId(mosaicHex);

// Get the mosaic info
var mosaicInfo = await client.MosaicHttp.GetMosaic(mosaicId);

Console.WriteLine($"Mosaic info {mosaicInfo}");
```
## Get mosaic names
```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var list = new List<string>
{ "0DC67FBE1CAD29E3" };

// Get the mosaic info
var mosaicNames = await client.MosaicHttp.GetMosaicNames(list);

foreach(var name in mosaicNames) {
   Console.WriteLine($"Mosaic name {name}");
}
```

## Creating a mosaic

We are going to create 1.000.000 mosaic units.

```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var networkType = client.NetworkHttp.GetNetworkType().Wait();

var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", networkType);

// Generates random mosaic nonce
var nonce = MosaicNonce.CreateRandom();

var mosaicId =  MosaicId.CreateFromNonce(nonce, account.PublicAccount.PublicKey);
// Defines the mosaic
var mosaicDefinitionTransaction = MosaicDefinitionTransaction.Create(
    nonce,
    mosaicId,
    Deadline.Create(),
    MosaicProperties.Create(
        supplyMutable: true,
        transferable: true,
        levyMutable: false,
        divisibility: 0,
        duration: 1000
    ),
    networkType);

// Defines the mosaic supply
var mosaicSupplyChangeTransaction = MosaicSupplyChangeTransaction.Create(
    Deadline.Create(),
    mosaicDefinitionTransaction.MosaicId,
    MosaicSupplyType.INCREASE,
    1000000,
    networkType);

var aggregateTransaction = AggregateTransaction.CreateComplete(
    Deadline.Create(),
    new List<Transaction>
    {
        mosaicDefinitionTransaction.ToAggregate(account.PublicAccount),
        mosaicSupplyChangeTransaction.ToAggregate(account.PublicAccount)
    },
    networkType);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

var signedTransaction = account.Sign(aggregateTransaction,generationHash);

// Announces the transaction to create mosaic
await client.TransactionHttp.Announce(signedTransaction);

// Get the mosaic info
var mosaicInfo = await client.MosaicHttp.GetMosaic(mosaicId);

Console.WriteLine($"Mosaic info {mosaicInfo}");
```

## Modifying mosaic supply

Let's increase the initial supply of the created mosaic to 2.000.000

```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var networkType = client.NetworkHttp.GetNetworkType().Wait();

var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", networkType);

// Defines the mosaic supply
var mosaicSupplyChangeTransaction = MosaicSupplyChangeTransaction.Create(
    Deadline.Create(),
    mosaicDefinitionTransaction.MosaicId,
    MosaicSupplyType.INCREASE,
    2000000,
    networkType);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

var signedTransaction = account.Sign(aggregateTransaction,generationHash);

// Announces the transaction to create mosaic
await client.TransactionHttp.Announce(signedTransaction);

// Get the mosaic info
var mosaicInfo = await client.MosaicHttp.GetMosaic(mosaicId);

Console.WriteLine($"Mosaic info {mosaicInfo}");
```

Decrease your mosaic supply by changing MosaicSupplyType.INCREASE to
MosaicSupplyType.DECREASE

## Linking a namespace to a mosaic

An account can link a registered name (namespace or subnamespace) with a mosaic

```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var networkType = client.NetworkHttp.GetNetworkType().Wait();

// The registered account
var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", networkType);

// The registered namespace
var namespaceId = new NamespaceId("proximax.xpx");

// The registered mosaic
var mosaicId = new MosaicId(8414911888806253036);

// Creates the alias transaction
var mosaicAliasTransaction = AliasTransaction.CreateForMosaic(
    mosaicId,
    namespaceId,
    AliasActionType.LINK,
    Deadline.Create(),
    networkType
);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

// Signs the transaction
var aliasSignedTransaction = account.Sign(mosaicAliasTransaction, generationHash);

// Announces to the network
await client.TransactionHttp.Announce(aliasSignedTransaction);
```
Once the namespace linked to the mosaic transaction confirmed. You may send mosaic to another account using the namespace info instead of defining the complete mosaicId.

```C#
// Generates new account
var newAccount = Account.GenerateNewAccount(networkType);

// Creates transfer transaction, send 10 mosaic units using
// the alias namespace proximax.xpx instead of mosaic id 8414911888806253036
// to the new account address
var transferTransaction = TransferTransaction.Create(
    Deadline.Create(),
    newAccount.Address,
    new List<Mosaic>()
    {
        new Mosaic(new NamespaceId("proximax.xpx"), 10)
    },
    PlainMessage.Create("Send some mosaic to new address"),
    networkType
);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

// Signs the transaction using the registered account
// that owned the registered namespace and mosaic
var signedTransaction = account.Sign(transferTransaction,generationHash);

// Announces to the network
await client.TransactionHttp.Announce(signedTransaction);

// Verifies whether the new account had 10 mosaic units
var newAccountInfo = await client.AccountHttp.GetAccountInfo(newAccount.Address);

Console.WriteLine($"{nameof(newAccountInfo)} : {newAccountInfo}");
```