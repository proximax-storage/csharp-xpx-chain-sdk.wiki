# Account

An account is a key pair (private and public key) associated with a mutable state stored on the blockchain

A private key is a key to an account. Anyone having the private key to an account can initiate any account related action.

The public key can be used to verify signatures of the account. The public key is stored in the blockchain with the first issued transaction. An account which has not issued any transaction has its public key field empty.

Each account has a unique address. You will normally share the derived address instead, as it is shorter and gathers more information.

## Creating and opening an account

### Generate new account

```C#
var account = Account.GenerateNewAccount(NetworkType.MIJIN_TEST);

Console.WriteLine($"{nameof(Account)} : {account}");
```

### Create a new account if you already have a private key

```C#
var account = Account. CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C ",NetworkType.MIJIN_TEST);

Console.WriteLine($"{nameof(Account)} : {account}");
```

You may need to take note of your account address, the public key and private key for retrieving your account information later.

## Getting the account information

Your newly created account may not available on the blockchain network yet. You may need to announce your account to the network either making a new transaction from your account or receive the transaction from another account.

The quickest way to make your account available on the blockchain network is to request the XPX currency from our Testnet faucet. The Testnet faucet will make the first transaction to your account address and announce your account to the network.

Open your browser and navigate to Proximax Sirius BC Testnet Faucet. Enter your account address and click send button.

![alt text](images/proximax-faucet.png "Logo Title Text 1")

Wait for 15 seconds and check your account information

```C#
// Creates an instance of SiriusClient
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io/");

// Generates a new account
var account = Account.GenerateNewAccount(NetworkType.MIJIN_TEST);

// Gets the account information
var accountInfo = await client.AccountHttp.GetAccountInfo(account.Address);

Console.WriteLine($"{nameof(AccountInfo)} : {accountInfo}");
```

Verify the number of asset units ( [mosaics](Mosaic.md) ) in your account. At the moment you may only had 1 asset type which is the network XPX currency.

```C#
foreach (var asset in accountInfo.Mosaics)
{
    Console.WriteLine($"My asset : {asset.Id},No units: {asset.Amount}");
}
```

## Getting the account metadata information

An account can be used to represent the digital identity data. It contains additional metadata information (key-value storage) such as a link to the citizen's identity document record managed by the local government or simply the employee identification number.

ProximaX.Sirius.SDK allows you to [link the metadata information](Transaction-Metadata.md) to your account and retrieve the metadata information back easily.

```C#
var metadata = await client.MetadataHttp.GetMetadataFromAddress(account.Address);

foreach (var kv in accountMetadata.Fields)
{
  Console.WriteLine($"Key: {kv.Key}. Value: {kv.Value}");
}
```

## Getting the account filter information

Your account may configure a set of smart rules to block announcing or receiving transactions given a series of constraints.

Learn to add or remove account filter [here](Transaction-AccountFilter.md)

### Address filter

An account can decide to receive transactions only from an allowed list of addresses. Similarly, an account can specify a list of addresses that don’t want to receive transactions from.

Getting the account filter information from the transaction that has the block address

```C#
var accountFilter = await client.AccountHttp.GetAccountProperty(account.Address);

// Verify the list of block account addresses that don't want
// to receive transactions from
var blockedAddressFilter =
    accountFilter.AccountProperties.Properties
    .Single(p => p.PropertyType == PropertyType.BLOCK_ADDRESS);

// Display the blocked address
foreach (var ba in blockedAddressFilter.Values)
{
  Console.WriteLine($"Blocked Address {Address.CreateFromHex(ba.ToString())}");
}
```

### Mosaic filter

An account can configure a filter to permit incoming transactions only if all the mosaics attached are allowed. On the other hand, the account can refuse to accept transactions containing a mosaic listed as blocked

Getting the account filter information from transaction contains allowed mosaic

```C#
var accountFilter = await client.AccountHttp.GetAccountProperty(account.Address);

// Verify the list of mosaic allowed to receive from the transaction
var allowedMosaicFilter =
    accountFilter.AccountProperties.Properties.Single(ap =>
        ap.PropertyType == PropertyType.ALLOW_MOSAIC);

foreach (var am in allowedMosaicFilter.Values)
{
    // The mosaic id is an array of uint
    var arrayIds = JsonConvert.DeserializeObject<List<uint>>(am.ToString());

    // Create new mosaic id
    var mosaicId = new MosaicId(arrayIds.FromUInt8Array());

    // Display the mosaic id
    Console.WriteLine($"Mosaic Id {mosaicId}");
}
```

## Reading an account transactions

Get the list of confirmed transactions where an account is involved.

```C#
var transactions = await client.AccountHttp.Transactions(account.PublicAccount);

foreach (var tx in transactions)
{
    Console.WriteLine($"Transaction Info {tx}");
}
```

By default, the Proximax.Sirius.SDK provides up to 10 transactions. However, you can increase the page size up to 100 transactions.

```C#
// set page size up to 50 transactions
const int pageSize = 100;

// create query string
var queryParams = new QueryParams(pageSize, "");

var transactions = await client.AccountHttp.Transactions(account.PublicAccount, queryParams);

foreach (var tx in transactions)
{
    Console.WriteLine($"Transaction Info {tx}");
}

// to get more than 100 transactions, you need to make further request
// with the last transaction identifier known returned by the
// previous request
queryParams = new QueryParams(pageSize, transactions.Last().TransactionInfo.Id);

transactions = await client.AccountHttp.Transactions(account.PublicAccount, queryParams);

foreach (var tx in transactions)
{
    Console.WriteLine($"Transaction Info {tx}");
}
```

## Linking a namespace to an address

An account can link a registered name (namespace or subnamespace) with an account address. Once the link established, you can make send the transaction to the namespace or subnamespace instead of the account address.


```C#
// This is a registered namespace
var namespaceId = new NamespaceId("proximax.io");

// The account with network currency
var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", NetworkType.MIJIN_TEST);

// Creates the alias transaction to link the namespace
// to the account address
var namespaceAddressLinkTransaction = AliasTransaction.CreateForAddress(
    account.Address,
    namespaceId,
    AliasActionType.LINK,
    Deadline.Create(),
    NetworkType.MIJIN_TEST
);
// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

// Signs the transaction
var signedTransaction = account.Sign(namespaceAddressLinkTransaction,generationHash);

// Announce the transaction to the network
await client.TransactionHttp.Announce(signedTransaction);

// Verifies the namespace linked to the address
var namespaceInfo = await client.NamespaceHttp.GetNamespace(namespaceId);

Console.WriteLine($"Namespace links info {namespaceInfo.Alias}");

// Send some money to the namespace instead of account address
var seedAccount = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", NetworkType.MIJIN_TEST);

var transferTransaction = TransferTransaction.Create(
    Deadline.Create(),
    namespaceInfo.Id,
    new List<Mosaic>()
    {
        NetworkCurrencyMosaic.CreateRelative(10)
    },
    PlainMessage.Create("Send to 10 xpx to namespace"),
    client.NetworkHttp.GetNetworkType().Wait());

// Signs the transaction
signedTransaction = seedAccount.Sign(transferTransaction,generationHash);

// Announce the transaction to the network
await client.TransactionHttp.Announce(signedTransaction);

// Verifies the amount sent to the address linked to the namespace
var accountInfo = await client.AccountHttp.GetAccountInfo(account.Address);

Console.WriteLine($"Check account amount info {accountInfo.Mosaics}");

```