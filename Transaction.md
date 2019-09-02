A transaction generally represents a unit of work within a database system. In the case of blockchain, that is when an action signed by an account changes its state.

Transactions accepted by the network are stored permanently on blocks.

## Sending a transfer transaction

Transfer transactions are used to send mosaics between two accounts. They can hold a messages of length 1023 characters.

```C#
// Creates instance of SiriusClient
var client = new SiriusClient("https://bctestnet1.xpxsirius.io");

// Gets the network type 
var networkType = client.NetworkHttp.GetNetworkType().Wait();

// The registered account with some XPX currency
var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", networkType);

// Generates new account
var newAccount = Account.GenerateNewAccount(networkType);

// mosaic to be transferred
var mosaicToTransfer = NetworkCurrencyMosaic.CreateRelative(10);

// Creates transfer transaction, send 10 mosaic units using
// to the new account address
var transferTransaction = TransferTransaction.Create(
    Deadline.Create(),
    newAccount.Address,
    new List<Mosaic>()
    {
       mosaicToTransfer
    },
    PlainMessage.Create("Send some mosaic to new address"),
    networkType
);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

// Signs the transaction using the registered account
var signedTransaction = account.Sign(transferTransaction,generationHash);

// Announces to the network
await client.TransactionHttp.Announce(signedTransaction);

// Verifies whether the new account had 10 mosaic units
var newAccountInfo = await client.AccountHttp.GetAccountInfo(newAccount.Address);

Console.WriteLine($"{nameof(newAccountInfo)} : {newAccountInfo}");
```

## Monitoring a transaction

To make sure a transaction gets included in the blockchain after being announced, you must track the transaction using SiriusWebSocketClient listeners.

The listeners make receiving notifications possible when a transaction or event occurs in the blockchain.

```C#
// Creates instance of SiriusClient
var client = new SiriusClient("https://bctestnet1.xpxsirius.io");

// Gets the network type 
var networkType = client.NetworkHttp.GetNetworkType().Wait();

// The registered account with some XPX currency
var account = Account.CreateFromPrivateKey("85CFAB0E6079DAA58D7FF0990ACA64E571EC58527A16DB9391C87C436261190C", networkType);

// Generates new account
var newAccount = Account.GenerateNewAccount(networkType);

// mosaic to be transferred
var mosaicToTransfer = NetworkCurrencyMosaic.CreateRelative(10);

// Creates transfer transaction, send 10 mosaic units using
// to the new account address
var transferTransaction = TransferTransaction.Create(
    Deadline.Create(),
    newAccount.Address,
    new List<Mosaic>()
    {
       mosaicToTransfer
    },
    PlainMessage.Create("Send some mosaic to new address"),
    networkType
);

// Get the generation hash 
var generationHash = await siriusClient.BlockHttp.GetGenerationHash();

// Signs the transaction using the registered account
var signedTransaction = account.Sign(transferTransaction,generationHash);

// Creates instance of SiriusWebSocketClient to monitor transactions
// If you need to enable the secure protocol use
// new SiriusWebSocketClient("bctestnet1.xpxsirius.io", 3000,useSSL:true);
var ws = new SiriusWebSocketClient("bctestnet1.xpxsirius.io", 3000);

// Opens the listener
await ws.Listener.Open();

// Monitors if the websocker listener is alive by subscribing to NewBlock channel.
// Blocks are generated every 15 seconds in average, so a timeout can be raised if
// there is no response after 30 seconds.
ws.Listener.NewBlock()
  .Timeout(TimeSpan.FromSeconds(30))  
  .Subscribe(
    block => {
      Console.WriteLine($"New block is created {block.Height}");
    },
    err => {
      Console.WriteLine($"Unexpected error {err}");
      ws.Listener.Close();
    }
  );

// Monitors if there is any validation error with the issued transaction
var signerAddress = Address.CreateFromPublicKey(signedTransaction.Signer,networkType);

ws.Listener.TransactionStatus(signerAddress)
  .Timeout(TimeSpan.FromSeconds(30))  
  .Subscribe(
    // transaction info
    tx =>
    {
        Console.WriteLine($"Transaction id {tx.Hash} - status {tx.Status}");
    },
    // handle if any error occured
    txErr =>
    {
        Console.WriteLine($"Transaction error - {txErr}");
        ws.Listener.Close();
    });
  )

// Monitors if the transaction arrives the network but not yet include in the block
var unconfirmedTx = await ws.Listener.UnconfirmedTransactionsAdded(newAccount.Address)
                                     .Take(1)
                                     .Timeout(TimeSpan.FromSeconds(30);

// Monitors if the transaction get included in the block
var confirmedTx = await ws.Listener.ConfirmedTransactionsGiven(newAccount.Address)
                                   .Take(1)
                                   .Timeout(TimeSpan.FromSeconds(30);

// Announces to the network
await client.TransactionHttp.Announce(signedTransaction);

// Gets the results
var unconfirmedResult = await confirmedTx;

Console.WriteLine($"Request transaction {unconfirmedResult.TransactionInfo.Hash} reached network");

var confirmedResult = await confirmedTx;

Console.WriteLine($"Request confirmed with transaction {confirmedResult.TransactionInfo.Hash}");
```
