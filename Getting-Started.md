This is a quick start sample for new and existing .Net developers with minimal dependencies.

The ProximaX.Sirius.Chain.SDK is developed target .Net Standard 2.0, hence it is compatible with most operating systems (Windows, MacOS, Linux, and Android).

## 1. Install .Net

The ProximaX.Sirius.Chain.SDK works with .Net Core 2.0 or .Net Framework 4.6.1 and above. You will need the .Net SDK installed in your development environment.

Download the .Net SDK [here](https://dotnet.microsoft.com/download)

Note: It is recommended to use .Net Core 2.0 and above to develop your application either in Mac, Windows or Linux environment.

## 2. Create your application

Create your application using either the .Net CLI or the [Visual Studio tools](https://visualstudio.microsoft.com/)

```cli
dotnet new console -o ProximaXSiriusExamples

cd ProximaXSiriusExamples
```

## 3. Add package reference and restore the project packages

In .Net Core

```cli
dotnet add package csharp-xpx-chain-sdk

dotnet restore
```

If you are using legacy .Net Framework 4.6.1 and above

```nuget
Install-Package csharp-xpx-chain-sdk
```

## 4. How to use ProximaX.Sirius.Chain.SDK in your application?

Visual Studio Code and Visual Studio are very good IDE editors for .Net development.

Open the Program.cs file in your favourite editor.

1. First, you need to add the required namespaces ProximaX.Sirius.Chain.SDK for your application.

```C#
using Proximax.Sirius.Chain.Sdk;
using Proximax.Sirius.Chain.Sdk.Client;
```

2. Next, create an instance of SiriusClient, with the host URL for the ProximaX Sirius platform networks. 

   See the list of public networks [here](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/References)

```C#
var siriusClient = new SiriusClient("https://bctestnet1.xpxsirius.io");
```

3. Use the SiriusClient instance to verify the live network and get the current network type information.

```C#
var networkType = await siriusClient.NetworkHttp.GetNetworkType();

Console.WriteLine($"Current Network Type {networkType}");
```

4. The Proximax.Sirius.SDK library leverage the [Reactive Extensions(Rx)](https://github.com/dotnet/reactive) library for composing asynchronous and event-based programs using observable sequences and LINQ-style query operators. An alternative to use async/await like above, you can get the network type information by subscribing to the event stream.

```C#
siriusClient.NetworkHttp.GetNetworkType().Subscribe(
    // getting response info
    networkInfo =>
        Console.WriteLine($"Current Network Type {networkType}"),
    // if any error occurred
    error =>
        Console.WriteLine($"Unexpected error occurred {error}")
)
```


5. Full sample code for Program.cs below

```C#
using System;
using System.Reactive.Linq;
using System.Threading.Tasks;
using Proximax.Sirius.Chain.Sdk.Client;

namespace Proximax.Sirius.Sdk.NetCore.Examples
{
    class Program
    {
        static void Main(string[] args)
        {
            GetNetworkTypeInfo().Wait();
        }

        private static async Task GetNetworkTypeInfo()
        {
            var siriusClient = new SiriusClient("https://bctestnet1.xpxsirius.io");

            var networkType = await siriusClient.NetworkHttp.GetNetworkType();

            Console.WriteLine($"Current Network Type {networkType}");
        }
    }
}

```

## Next Steps

- [Creating and opening an account](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)

- [Getting an account information](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)

- [Getting an account metadata information](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)

- [Getting an account filter information](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)

- [Reading an account transactions](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)

- [Linking a namespace to account address](https://github.com/proximax-storage/csharp-xpx-catapult-sdk/wiki/Account)
