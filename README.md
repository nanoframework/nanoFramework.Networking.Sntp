[![.NET nanoFramework, supported by the .NET Foundation](https://raw.githubusercontent.com/nanoframework/.github/main/nf-readme-header.png)](https://nanoframework.net/?ref=readme)

# nanoFramework.Networking.Sntp

Manage the SNTP client on a .NET nanoFramework device to synchronize its system time with network time servers.

[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=nanoframework_lib-nanoFramework.Networking.Sntp&metric=alert_status)](https://sonarcloud.io/dashboard?id=nanoframework_lib-nanoFramework.Networking.Sntp) [![Reliability](https://sonarcloud.io/api/project_badges/measure?project=nanoframework_lib-nanoFramework.Networking.Sntp&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=nanoframework_lib-nanoFramework.Networking.Sntp) [![NuGet downloads](https://img.shields.io/nuget/dt/nanoFramework.Networking.Sntp?label=downloads)](https://www.nuget.org/packages/nanoFramework.Networking.Sntp/) [![Discord](https://img.shields.io/discord/478725473862549535?logo=discord&logoColor=white&label=discord&color=7289DA)](https://discord.gg/gCyBu8T)

**[Documentation](https://docs.nanoframework.net/)** · [Report an issue](https://github.com/nanoframework/Home/issues/new/choose)

## Packages

| Package | What it's for | Stable (main) | Preview (develop) |
|:--|:--|:--|:--|
| [nanoFramework.Networking.Sntp](https://www.nuget.org/packages/nanoFramework.Networking.Sntp/) | SNTP client management | [![NuGet](https://img.shields.io/nuget/v/nanoFramework.Networking.Sntp?label=)](https://www.nuget.org/packages/nanoFramework.Networking.Sntp/) [![Build](https://dev.azure.com/nanoframework/nanoFramework.Networking.Sntp/_apis/build/status/Networking.Sntp?repoName=nanoframework%2FnanoFramework.Networking.Sntp&branchName=main)](https://dev.azure.com/nanoframework/nanoFramework.Networking.Sntp/_build/latest?definitionId=1&repoName=nanoframework%2FnanoFramework.Networking.Sntp&branchName=main) | [![NuGet](https://img.shields.io/nuget/vpre/nanoFramework.Networking.Sntp?label=&color=orange)](https://www.nuget.org/packages/nanoFramework.Networking.Sntp/absoluteLatest) [![Build](https://dev.azure.com/nanoframework/nanoFramework.Networking.Sntp/_apis/build/status/Networking.Sntp?repoName=nanoframework%2FnanoFramework.Networking.Sntp&branchName=develop)](https://dev.azure.com/nanoframework/nanoFramework.Networking.Sntp/_build/latest?definitionId=1&repoName=nanoframework%2FnanoFramework.Networking.Sntp&branchName=develop) |

## Quick start

With the device connected to a network, start the SNTP client:

```csharp
using nanoFramework.Networking;

public class Program
{
    public static void Main()
    {
        Sntp.Start();
    }
}
```

The client periodically contacts its configured servers and updates the system time after a successful synchronization. The default interval is one hour.

## Usage

The default server addresses are `0.pool.ntp.org` and `1.pool.ntp.org`. Set `Sntp.Server1` and `Sntp.Server2` to use different servers. Use `Sntp.UpdateNow()` to request an immediate synchronization, `Sntp.IsStarted` to check whether the client is running, and `Sntp.Stop()` to stop it.

See the [SNTP API reference](https://docs.nanoframework.net/api/nanoFramework.Networking.Sntp.html) for details.

[//]: # (BEGIN nf-footer: managed centrally, do not edit in this repo)
---

## Feedback and support

Ask questions and share what you're building on [Discord](https://discord.gg/gCyBu8T). Report bugs and request features in the [issue tracker](https://github.com/nanoframework/Home/issues/new/choose). For commercial support, talk to one of our [engineering partners](https://nanoframework.net/partner-program/?ref=readme).

## Contributing

Contributions are welcome, including first-timers. Start with the [contributing guide](https://docs.nanoframework.net/content/contributing/index.html). Everyone who has contributed is listed in [CONTRIBUTORS](https://github.com/nanoframework/Home/blob/main/CONTRIBUTORS.md).

## Support the project

.NET nanoFramework is maintained by a small team and its community. If it helps you or your company, please consider [sponsoring the project](https://nanoframework.net/support-nanoframework/?ref=readme).

## License

Licensed under the [MIT license](https://github.com/nanoframework/nanoFramework.Networking.Sntp/blob/main/LICENSE.md).

## .NET Foundation and Code of Conduct

This project is supported by the [.NET Foundation](https://dotnetfoundation.org) and follows its [Code of Conduct](https://dotnetfoundation.org/code-of-conduct), based on the Contributor Covenant.

[//]: # (END nf-footer)
