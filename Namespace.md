Namespaces allow you to create an on-chain unique place for your business and your assets on the ProximaX Sirius blockchain.

## Getting a namespace information

```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var namespaceName = "proximax";

// Creates a new namespace
var namespaceId = new NamespaceId(namespaceName);

// Check namespace info
namespaceInfo = await client.NamespaceHttp.GetNamespace(namespaceId);

Console.WriteLine($"Namespace info {namespaceInfo}");
```

## Registering a namespace

In order to register a namespace, you must have an account with the network currency.

Create an account and obtain the network currency [here](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)

```C#
var client = new SiriusClient("https://bctestnet1.brimstone.xpxsirius.io");

var namespaceName = "proximax";

// Creates a new namespace
var namespaceId = new NamespaceId(namespaceName);

// Verifies the namespace is available
var namespaceInfo = await client.NamespaceHttp.GetNamespace(namespaceId);

if (namespaceInfo != null)
{
    throw new ArgumentNullException($"Namespace already exits");
}

var registerNamespaceTransaction = RegisterNamespaceTransaction.CreateRootNamespace(
        Deadline.Create(),
        namespaceName,
        (ulong)100,
        NetworkType.MIJIN_TEST);

// Account with at least 100 XPX
var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C"
    , NetworkType.MIJIN_TEST);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

var signedTransaction = account.Sign(registerNamespaceTransaction,generationHash );

// Announce transaction
await client.TransactionHttp.Announce(signedTransaction);

// Check namespace info
namespaceInfo = await client.NamespaceHttp.GetNamespace(namespaceId);

Console.WriteLine($"Namespace info {namespaceInfo}");
```

## Creating a subnamespace

Once you have a registered root namespace, you can create up to 3 levels of subnamespaces.

Subnamespaces do not have a renting duration. They have the same one as their parent namespace.

```C#
var namespaceName = "xpx";
var namespaceId  = new NamespaceId("xpx");
var parentNamespaceId = new NamespaceId("proximax");

// create a subnamespace
var registerSubNamespaceTransaction = RegisterNamespaceTransaction.CreateSubNamespace(
    Deadline.Create(),
    namespaceName,
    parentNamespaceId,
    NetworkType.MIJIN_TEST
);

// Announce transaction
await client.TransactionHttp.Announce(signedTransaction);

// Check namespace info
namespaceInfo = await client.NamespaceHttp.GetNamespace(namespaceId);

Console.WriteLine($"Namespace info {namespaceInfo}");
```

