# Objective

Our legacy application is a Windows Forms app built on .NET Framework 4.8. Let's say that you want to rehost/replatform your existing application. There is a way to do that, using the [.NET Upgrade Assistant](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview#upgrade-with-the-cli-tool), which we'll explore in this lab.

> The .NET Upgrade Assistant is available from Visual Studio, but since we're working in VS Code or a GitHub Codespace, we can also do it via the command line.

## Steps

### Install tools

The Upgrade Assistant can be registered with the `dotnet` CLI by running the following command:

```bash
dotnet tool install -g --ignore-failed-sources upgrade-assistant
```

### Run the Upgrade Assistant

Now we can run it against our legacy project:

```bash
upgrade-assistant upgrade ./code/start/legacy/Project_HMS/Project_HMS
```

A command line wizard will guide you through the steps needed for migration.

#### Upgrade type

First, it will ask you for the type of upgrade you want to do. If you want to keep the original code base and make a copy of it for migration, choose `Side-by-side project upgrade`. If you want to change the current code base, you can do an `In-place project upgrade`.

Since we use Git for version control, there is no problem in doing an `In-place project ugprade`, since we can always revert our changes in case of problems.

#### Preferred targat framework

Now, we have to choose which version of .NET our application should run on. Microsoft has made Windows Forms available in modern .NET, so we can choose a new framework. Let's go for `.NET 8.0`, which has LTS until November, 2026.

If you're feeling adventurous, you can choose `.NET 9.0`, but that is still in preview.

After choosing the target framework, the assistant will ask for confirmation to continue. Type `y` and `<enter>` to begin the process.

#### The upgrade process

The Upgrade Assistant will now scan the code of your legacy project and determine how to modernize it to `.NET 8.0`.

Most notably, it will need to rewrite the `Project_HMS.csproj` file to modern format. Other than that, it will find little to no issues in upgrading the code, since it is compatible with Windows Forms in .NET 8.0.

#### Review the changes

After the Upgrade Assistant is done, you can review the changes it dit by looking at the changes in the Source Control tab of your IDE. There should be changes to 3 files:

- `Project_HMS.sln` was changed because it replaced the C# project of the Windows Forms app
- `Project_HMS.csproj` was rewritten to modern C# format
- `AssemblyInfo.cs` was removed, because the information that was in there has now moved to the `.csproj`

If you look closely at the changes in `Project_HMS.csproj`, you'll see that it also figured out that it needed to install some Nuget packages. Some references that used to be "framework references" in Visual Studio should now be Nuget packages. In particular, it added:

```xml
    <PackageReference Include="Microsoft.CSharp" Version="4.7.0" />
    <PackageReference Include="System.Data.DataSetExtensions" Version="4.5.0" />
```

## Follow up

> The .NET Upgrade Assistant is a helpful tool for upgrading your projects to a newer framework. It can be used for various project types. For example: upgrading an Azure Functions from .NET 6 to .NET 8 with `dotnet-isolated-worker`, which is a non-trivial migration.

Now that you have upgraded the application to .NET 8.0, there may be issues you need to resolve manually to further modernize the code. This guide can help with this: [Modernize after upgrading to .NET from .NET Framework](https://learn.microsoft.com/en-us/dotnet/core/porting/modernize)

This lab aims to make you aware of the .NET Upgrade Assistant as a first step for modernizing legacy code. We are not going to dwell on the Windows Forms application much longer, because we have AI to help us take the application much further 🤖.