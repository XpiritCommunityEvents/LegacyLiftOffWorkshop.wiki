# Safe storage of app secrets in development in ASP.NET Core

We should never store passwords or other sensitive data in source code or configuration files. There are some basic rules you should apply in order to safely develop software:

* Production secrets shouldn't be used for development or testing.
* Secrets shouldn't be deployed with the app.
* Production secrets should be accessed through a controlled means like Azure Key Vault.

## Environment variables

Environment variables are used to avoid storage of app secrets in code or in local configuration files. Environment variables override configuration values for all previously specified configuration sources.

Consider an ASP.NET Core web app in which Individual User Accounts security is enabled. A default database connection string is included in the project's `appsettings.json` file with the key `DefaultConnection`. The default connection string is for LocalDB, which runs in user mode and doesn't require a password. During app deployment, the `DefaultConnection` key value can be overridden with an environment variable's value. The environment variable may store the complete connection string with sensitive credentials.

## Secret Manager

The _Secret Manager_ tool stores sensitive data during application development. In this context, a piece of sensitive data is an app secret. App secrets are stored in a separate location from the project tree. The app secrets are associated with a specific project or shared across several projects. The app secrets aren't checked into source control. To use the secret manager tool we need to take the following steps:

### Use the CLI

The Secret Manager tool includes an init command. To use user secrets, run the following command in the directory of the project you want to add user secrets to:

``` console
dotnet user-secrets init
```

The preceding command adds a `<UserSecretsId>` element within a `<PropertyGroup>` of the project file. By default, the inner text of `<UserSecretsId>` is a GUID. The inner text is arbitrary, but is unique to the project. The result in your project file now looks like this:

``` XML
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <UserSecretsId>2d3832d7-afa2-4843-93c0-0da056a4f858</UserSecretsId>
  </PropertyGroup>
```

### Set a secret

To define an app secret consisting of a key and its value you can use the command line. The secret is associated with the project's `<UserSecretsId>` value. For example, run the following command from the directory in which the project file exists:

``` console
dotnet user-secrets set "OpenAI:EndPoint" "<Endpoint copied from playground>"
dotnet user-secrets set "OpenAI:ApiKey" "<your API Key>"
dotnet user-secrets set "OpenAI:Model" "gpt4-o"
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "connectionstring from the data access class"
```

### Access the secret from code

In your application's code you can simply use the data that is available for the application using the environment. E.g. to retrieve the connectionstring you can simply use dependency injection and require an `IConfiguration` to be injected and from there, retrieve the value as follows:

``` c#
   public DataAccess(IConfiguration configuration)
   {
       string connectionstring = configuration.GetSection("ConnectionStrings").GetValue<string>("DefaultConnection");

       this.Sqlcon = new SqlConnection(connectionstring);
       this.Sqlcon.Open();
   }
```

The values you entered from OpenAI are used in subsequent labs and can be retrieved the same way as with the connection string.