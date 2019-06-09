Mosaics are part of what makes the Smart Asset System unique and flexible. They are fixed assets on the ProximaX Sirius blockchain that can represent a set of multiple identical things that do not change.

A mosaic could be a token, but it could also be a collection of more specialized assets such as reward points, shares of stock, signatures, status flags, votes or even other currencies.

## Getting mosaic information

```C#
var client = new SiriusClient("https://bctestnet1.xpxsirius.io");

var mosaicHex = "85BBEA6CC462B244";

// Creates a new mosaic
var mosaicId = new MosaicId(mosaicHex);

// Get the mosaic info
var mosaicInfo = await client.MosaicHttp.GetMosaic(mosaicId);

Console.WriteLine($"Mosaic info {mosaicInfo}");
```

## Creating a mosaic

We are going to create 1.000.000 mosaic units.

```C#
var client = new SiriusClient("https://bctestnet1.xpxsirius.io");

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

var signedTransaction = account.Sign(aggregateTransaction);

// Announces the transaction to create mosaic
await _fixture.TransactionHttp.Announce(signedTransaction);

// Get the mosaic info
var mosaicInfo = await client.MosaicHttp.GetMosaic(mosaicId);

Console.WriteLine($"Mosaic info {mosaicInfo}");
```

## Modifying mosaic supply

Let's increase the initial supply of the created mosaic to 2.000.000

```C#
var client = new SiriusClient("https://bctestnet1.xpxsirius.io");

var networkType = client.NetworkHttp.GetNetworkType().Wait();

var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", networkType);

// Defines the mosaic supply
var mosaicSupplyChangeTransaction = MosaicSupplyChangeTransaction.Create(
    Deadline.Create(),
    mosaicDefinitionTransaction.MosaicId,
    MosaicSupplyType.INCREASE,
    2000000,
    networkType);


var signedTransaction = account.Sign(aggregateTransaction);

// Announces the transaction to create mosaic
await _fixture.TransactionHttp.Announce(signedTransaction);

// Get the mosaic info
var mosaicInfo = await client.MosaicHttp.GetMosaic(mosaicId);

Console.WriteLine($"Mosaic info {mosaicInfo}");
```

Decrease your mosaic supply by changing MosaicSupplyType.INCREASE to
MosaicSupplyType.DECREASE

## Linking a namespace to a mosaic

