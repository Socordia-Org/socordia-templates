## Install the Socordia SDK

The templates reference the SDK without a version:

```xml
<Project Sdk="Socordia.Sdk">
```

So the SDK has to be installed into the `Sdks` folder of your .NET SDK, next to `Microsoft.NET.Sdk`. The SDK targets
`net11.0`, so the highest installed .NET SDK is used.

Download the [install script](https://github.com/Socordia-Org/Socordia/blob/main/scripts/install-socordia-sdk.ps1) from
the Socordia repository and run it in PowerShell 5.1 or PowerShell 7. It downloads the latest `Socordia.Sdk` package
from nuget.org and installs it; on Windows it asks for administrator rights, because the dotnet installation is usually
protected:

```powershell
.\install-socordia-sdk.ps1
```

The VS Code extension has the command **Socordia: Install Socordia SDK**, which does the same as the script. Without
the script, download the [Socordia.Sdk package](https://www.nuget.org/packages/Socordia.Sdk), extract the `.nupkg` as
a zip and copy its content into `<dotnet>\sdk\<version>\Sdks\Socordia.Sdk` (the folder that contains `Sdk\Sdk.props`).

## console-app

Template for creating .NET core console applications in Socordia. 

### How to run
1. Install socordia templates
2. `dotnet new console -lang Socordia`
3. `dotnet restore`
4.  Modify `program.scs` (optional)
5. `dotnet run`

## library

Template for creating Socordia class libraries.

### How to run
1. Install socordia templates
2. `dotnet new library -lang Socordia`
3. `dotnet restore`
4. Modify `Class1.scs` (optional)
5. `dotnet build`

## mstest

Template for creating an MSTest test project in Socordia.

### How to run
1. Install socordia templates
2. `dotnet new mstest -lang Socordia`
3. `dotnet restore`
4. Modify `UnitTest1.scs` and `UnitTest1.implementation.scs` (optional)
5. `dotnet test`

## analyzer

Template for creating a NuGet package with a Socordia diagnostic analyzer and code fix provider, written in Socordia.

### How to run
1. Install socordia templates
2. `dotnet new socordia-analyzer -n MyAnalyzer`
3. `dotnet restore`
4. Replace the example rule (`SOC900`) in `Analyzer1Analyzer.scs` and its repair in `Analyzer1CodeFix.scs`
5. `dotnet pack`

### Package convention

The project sets `<IsAnalyzer>true</IsAnalyzer>`; the Socordia SDK then packs the assembly into the folder
`analyzers/socordia/` of the NuGet package automatically, so the project needs no `None` pack item of its own.
`SocordiaBuildTask` receives the resolved analyzer assets from the .NET SDK and keeps only the ones below
`analyzers/socordia/`; analyzers for C# or VB in the usual `analyzers/dotnet/...` folders are ignored. See
`docs/analyzers.md` in the Socordia repository for the contract and the `.editorconfig` severity keys.

## refactoring

Template for creating a NuGet package with a Socordia refactoring provider (`IRefactoringProvider`), written in
Socordia. It contains no diagnostic; the language server loads the provider from the same
`analyzers/socordia/` package convention as analyzers and code fixes.

### How to run
1. Install socordia templates
2. `dotnet new socordia-refactoring -n MyRefactoring`
3. `dotnet restore`
4. Replace the example refactoring (`Add a final newline`) in `Refactoring1Refactoring.scs`
5. `dotnet pack`

## editorconfig

A file template for a sensible `.editorconfig` of Socordia source files. It sets indentation, line endings, the
formatter keys (`socordia_*`), naming rules for all declaration kinds, and example diagnostic severities.

### How to run
1. Install socordia templates
2. `dotnet new socordia-editorconfig`

The console, library, analyzer and refactoring templates already contain this `.editorconfig`.