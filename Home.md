## Building

Headquarters targets the .NET Standard 1.5 framework and is built using Visual Studio 2017. It requires:

* NETStandard.Library >= 1.6.1 (Available with .NET Standard 1.5)
* Newtonsoft.Json >= 10.0.2
* System.ComponentModel.TypeConverter >= 4.3.0
* System.Threading.Thread >= 4.3.0

All of which are available on NuGet.

You will also need .NET Core installed.

To build, run dotnet restore followed by dotnet build in the base directory.

## Creating Commands

* [[The IObjectContext|Object-Contexts]]
* [[Basic Commands|Basic-Commands]]
* [[Commands with Subcommands|Subcommands]]
* [[Asynchronous Commands|Asynchronous-Commands]]
* [[Bringing it all together|Commands]]