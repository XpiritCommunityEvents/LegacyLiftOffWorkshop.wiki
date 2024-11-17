## Objectives

Our legacy Forms application used a custom login page and holds user names and passwords in its own database. What's worse, these passwords are stored in plain text. We have much better ways of dealing with user credentials nowadays.

In this lab, we will add Microsoft EntraID authentication to the Blazor app, replacing the old authentication method. In addition, we will add more fine grained authorization using roles.

## Important info

To save time, we have prepared an EntraID tenant with an app registration for you. In addition, we've created two user accounts that you can work with to test the authentication and authorization. If you have experience with Microsoft EntraID, you can also use your own tenant, but it will require some work to setup your app registration, reply url's, app roles and app role assignments. We recommend using the tenant and registrations we have prepared for this HOL.

### EntraID tenant

| | |
| - | - |
| Tenant ID | `96e49a13-05af-4172-8df0-b4b3cf98dd20` |
| Tenant domain | `xebiacommunityeventsoutlook.onmicrosoft.com` |

### Details about the app registration

| | |
| - | - |
| Name | `HMS Blazor` |
| ClientId | `f1d141cf-c7fe-442d-93ec-53a72a416d8a` |
| Authority | `https://login.microsoftonline.com/96e49a13-05af-4172-8df0-b4b3cf98dd20` |
| PrincipalId | `0a4aa37c-2b18-4140-a72f-fbd064594fcf` (used for app role assignments) |

### App roles

The app registration publishes two app roles: `Role.Owner` and `Role.Manager`. App roles can be used to do fine grained authorization checks in the application.

| Role | ID | Name |
| - | - | - |
| Owner | `abf552d3-cc1b-49ef-b3a1-30fbba20230f` | `Role.Owner` |
| Manager | `e0dba571-6d4e-4d41-ac60-6a58d3f4064f` | `Role.Manager` |

> Note: you can assign app roles to an EntraID User using the Graph. See [Grant an appRoleAssignment to a user](https://learn.microsoft.com/en-us/graph/api/user-post-approleassignments).

### User accounts

These are the user accounts you use for testing the integration. Sign in with these credentials and see how the integration works.

| User name | Password | Roles |
| - | - | - |
| `hms_owner@xebiacommunityeventsoutlook.onmicrosoft.com` | `I0wnHotel$` | `Role.Owner`, `Role.Manager` |
| `hms_manager@xebiacommunityeventsoutlook.onmicrosoft.com` | `Manager4Life?` | `Role.Manager` |

As you can see, the `hms_owner` user has both the `Role.Owner` and the `Role.Manager` roles, whereas `hms_manager` only has `Role.Manager`. This means that we can give `hms_owner` additional access to certain features.

> ⚠️ When logging in with these user accounts, Entra ID may ask you to setup Multi-Factor Authentication. Since all participants need access to these accounts for the labs, please choose `Ask later`.

## Steps

### Setup authentication in HmsBlazor

To enable authentication in our Blazor app, we need to add some Nuget packages to the `HmsBlazor.csproj`. Add the following packages to the `<PackageReferences>` node:

```xml
    <PackageReference Include="Microsoft.Identity.Web" Version="3.3.1" />
    <PackageReference Include="Microsoft.Identity.Web.UI" Version="3.3.1" />
```

The `Microsoft.Identity.Web.UI` provides some basic building blocks for signing in and out of the application.

In the `appsettings.json` of the `HmsBlazor` project, add the following section:

```json
  "EntraID": {
    "TenantId": "96e49a13-05af-4172-8df0-b4b3cf98dd20",
    "Instance": "https://login.microsoftonline.com",
    "Authority": "https://login.microsoftonline.com/96e49a13-05af-4172-8df0-b4b3cf98dd20",
    "ClientId": "f1d141cf-c7fe-442d-93ec-53a72a416d8a",
    "Scopes": "f1d141cf-c7fe-442d-93ec-53a72a416d8a/.default",
    "CallbackPath": "/signin-oidc",
    "ValidateAuthority": true
  }  
```

This configuration lets the authentication middleware know that it has to use our preconfigured EntraID tenant and app registration. The `CallbackPath` is where EntraID will send the browser, passing the token after being authenticated. This _must_ match what is configured in the app registration in EntraID.

You need one more setting, which is the `ClientSecret` of the app registration used for this lab. The `ClientSecret` is required for the server side app to request a token for its API. The client side application will use the user's authentication cookie, but the server must manage its own tokens.

Add the following client secret to the Dotnet User Secrets:

```bash
dotnet user-secrets set "EntraID:ClientSecret" "Kq38Q~VHCmgukfDJclWeg7rAywlfpDDAOKU3Vbgy"
```

Now, we need to set up the authentication and authorization middleware, by registering a few services in the `Program.cs` of the `HmsBlazor` project:

Add the following lines just before the line `var app = builder.Build();`:

```csharp
// ...

var entraConfig = builder.Configuration.GetSection("EntraID");

builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("EntraID"));

builder.Services.AddAuthentication()
    .AddJwtBearer("Bearer", options =>
    {
        options.Authority = entraConfig.GetValue<string>("Authority");
        options.Audience = entraConfig.GetValue<string>("ClientId");
    });

builder.Services.AddControllersWithViews()
                .AddMicrosoftIdentityUI();

builder.Services.AddAuthorization(options =>
{
     options.DefaultPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .AddAuthenticationSchemes(CookieAuthenticationDefaults.AuthenticationScheme, OpenIdConnectDefaults.AuthenticationScheme, JwtBearerDefaults.AuthenticationScheme)
        .Build();
    options.FallbackPolicy = options.DefaultPolicy;
});

// ...

var app = builder.Build();
```

This adds authentication middleware, configured to use the Microsoft Identity framework and configuration that we just added to `appsettings.json`.

In addition to the OpenID Connect authentication against Microsoft Entra ID, we also add JWT Bearer authentication. The reason for this is that the server side web pages will use `Bearer` authentication using a token they request for accessing the API. Even though the API runs in the same app, when calling it over HTTP, a `Bearer` token is needed. Adding `JwtBearerDefaults.AuthenticationSchema` to the list of supported schemas will allow the API to validate those `JWT` tokens.

You will need to add `using` statements to the top of the file to resolve all the statements you just added:

```csharp
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;
using Microsoft.Identity.Web.UI;
using Microsoft.AspNetCore.HttpOverrides;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Authentication.Cookies;
```

Next, we need to tell the application that it has to use the authorization and authentication middleware. Scroll down a bit in `Program.cs` and add the following lines:

```csharp
// these 2 lines already exist
app.UseStaticFiles();
app.UseAntiforgery();

// Add the following code:
var forwardedHeadersOptions = new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost
};
forwardedHeadersOptions.KnownNetworks.Clear(); // Loopback by default, this clears it
forwardedHeadersOptions.KnownProxies.Clear(); // Loopback by default, this clears it

app.UseForwardedHeaders(forwardedHeadersOptions);

app.UseAuthentication();
app.UseAuthorization();

// this line already exists
app.MapRazorComponents<App>()
```

And, if you did not do so already in the earlier labs for adding API's, add:

```csharp
app.MapControllers(); // just before app.Run();
```

The order of these statements are important, so make sure you add them in the spot indicated above.

Now the application is able to perform authentication and you can do authorization checks. But this will not happen automatically. You have to specify which pages should have authorization. We will do this in the next steps.

> 👉🏻 The reason we added `app.UseForwardedHeaders(...)` is because GitHub Codespaces publishes your web app on an external URL: `https://<codespace-name>-7219.app.github.dev/`, which handles the port forwarding to your application running inside the Codespaces container while debugging. To make sure that the authentication reports the correct reply url to Entra ID (not `https://localhost:7219/signin-oidc` but your public Codespaces url), the app needs to listen to `X-Forwarded-*` headers which are sent to your app by the proxy server. See [Configure ASP.NET Core to work with proxy servers and load balancers](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer?view=aspnetcore-8.0#forwarded-headers) for more details.

> 👉🏻 When your Codespace was created, we have automatically added your public URL to the list of reply URLs in our app registration through some automation. Normally you would do this by hand or using Infrastructure as Code in Azure, but since the names/urls of all Codespaces are randomly generated, we automated this. If you're interested, you can review the `/.github/workflows/register-codespace.yml` to see how this was done automatically.

#### Handling Authentication UI

We have added UI elements for signing in and out of the application. Let's add some UI that lets the user sign in, and allows us to show/hide parts based on the signin status of the user.

First, replace the contents of `Routes.razor` with:

```html
<CascadingAuthenticationState>
    <Router AppAssembly="typeof(Program).Assembly" AdditionalAssemblies="new[] { typeof(Client._Imports).Assembly }">
        <Found Context="routeData">
            <AuthorizeRouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)" />
            <FocusOnNavigate RouteData="routeData" Selector="h1" />
        </Found>
    </Router>
</CascadingAuthenticationState>
```

This wraps the original `<Router>` element in a `<CascadingAuthenticationState>` and replaces `<RouteView>` with a `<AuthorizeRouteView>`. The result of this is that you can now use `<AuthorizeView>` directives in your pages for hiding/showing parts.

To make authorization easily available everywhere in your app, add the following lines to `_Imports.razor` in the `HmsBlazor` project.

```csharp
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Components.Authorization
```

Next, add a component for siging in and out of the app. Add a file to `HmsBlazor` under `Components/Layout` called `LoginDisplay.razor`:

```html
<AuthorizeView>
    <Authorized>
        Hello, @context.User.Identity.Name!
        <a href="MicrosoftIdentity/Account/SignOut">Sign Out</a>
    </Authorized>
    <NotAuthorized>
        <a href="MicrosoftIdentity/Account/SignIn">Sign In</a>
    </NotAuthorized>
</AuthorizeView>
```

This component displays the user's name and a "Sign Out" button when the user is signed in. When the user is not signed in, it will display a "Sign In" button. Note that the links for `Sign Out` and `Sign In` point to `/MicrosoftIdentity/Account/<action>`. These routes were automatically added when you called `builder.Services.AddControllersWithViews().AddMicrosoftIdentityUI();`.

In `MainLayout.razor`, replace the line that contains the "About" button (line 10) with:

```html
            <LoginDisplay />
```

This will embed the component you just created on every page.

#### Handling Access Denied

The authorization middleware will redirect to a default page when access is denied. Let's say you require a certain role to access a page. When the user doesn't have this role, the middleware will redirect the user to `/Account/AccessDenied`. We don't have a page in our application yet that handles this route.

Add a page to the `HmsBlazor.Client` project (under `Pages`) named `AccessDenied.razor`. Paste the following contents:

```html
@page "/MicrosoftIdentity/Account/AccessDenied"

<h3>Access Denied</h3>

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExaml1YnZjaGR6amR5M29nd2Rpem9xcjI4YXFkOWEwaGhuNWxyZDJ2aSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/owRSsSHHoVYFa/giphy.gif" />

<p>
    You are not authorized to access this resource.
</p>
```

#### Authorize on a per-page basis

If parts of your app are public, and certain pages not, you can use attributes on those restricted pages. This way, the user will only be asked to sign in when they try to open those pages. Let's use this model.

In `BillHistory.razor`, add the following lines at the top of the file:

```csharp
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize]
```

Now run the application and try to navigate to the `Bill History` page. Notice that you will be redirected to a Microsoft EntraID login page. Use the credentials of one of the users mentioned earlier to test this out.

After signing in, you should be able to view the page.

### Add role based access control

Let's say that we want to restrict access to the `Add Room` page to only the hotel owner. Managers should not be able to add rooms. We can do this by specifying which role should be present in the user's profile.

As mentioned above, we have assigned our test users to certain app roles that are present in the app registration. When a user signs in, these roles will be present in the JWT token returned by EntraID. Therefore, we can use this information for more fine grained access control.

Add the following lines to the top of the `AddRoom.razor` page:

```
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize(Roles = "Role.Owner")]
```

Here, we specify that the `Role.Owner` role is required to access this page.

Now, run the application, sign in with the `hms_manager` user and notice that you will be redirected to the `/Account/AccessDenied` page that we setup in the previous steps.

Open a new incognito / in-private window and browse to the application URL. Now, access the `Add Room` page and sign in with the `hms_owner` account. Now you should be able to access the page.

### Remove old login page

Now that we have setup a modern authentication and authorization method, you can remove the old login page from the code base.

Remove `Login.razor`

You can also remove the old `Logout` button from the `Home.razor` (Manager Dashboard) because we now have this nicely embedded in the header.

Finally, you would also cleanup the code paths that have to deal with authentication and the `Login` table from the database, but that is not part of this lab since we are working with an ephemeral database in a Docker container.