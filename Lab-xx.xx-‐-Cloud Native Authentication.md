## Objectives

Our legacy Forms application used a custom login page and holds user names and passwords in its own database. What's worse, these passwords are stored in plain text. We have much better ways of dealing with user credentials nowadays.

In this lab, we will add Microsoft EntraID authentication to the Blazor app, replacing the old authentication method. In addition, we will add more fine grained authorization using roles.

## Important info

To save time, we have prepared an EntraID tenant with an app registration for you. In addition, we've created two user accounts that you can work with to test the authentication and authorization. If you have experience with Microsoft EntraID, you can also use your own tenant, but it will require some work to setup your app registration, reply url's, app roles and app role assignments. We recommend using the tenant and registrations we have prepared for this HOL.

### EntraID tenant

| | |
| - | - |
| Tenant ID | `5076e6b9-cd96-42bb-be9e-b5553205867f` |
| Tenant domain | `vriesmarcel1972hotmail.onmicrosoft.com` |

## Details about the app registration

| | |
| - | - |
| Name | `HMS Blazor` |
| ClientId | `b0dde800-5763-4578-bfef-2df34c312b5e` |
| Authority | `https://login.microsoftonline.com/5076e6b9-cd96-42bb-be9e-b5553205867f` |
| PrincipalId | `1eeeb31b-7145-46d6-b8e4-715c16d8da55` (used for app role assignments) |

### App roles

The app registration publishes two app roles: `Role.Owner` and `Role.Manager`. App roles can be used to do fine grained authorization checks in the application.

| Role | ID | Name |
| - | - | - |
| Owner | `15840c58-944a-4486-8177-1fb015994d00` | `Role.Owner` |
| Manager | `604d3811-b467-4dfb-8211-9141b7b16a99` | `Role.Manager` |

> Note: you can assign app roles to an EntraID User using the Graph. See [Grant an appRoleAssignment to a user](https://learn.microsoft.com/en-us/graph/api/user-post-approleassignments).

### User accounts

These are the user accounts you use for testing the integration. Sign in with these credentials and see how the integration works.

| User name | Password | Roles |
| - | - | - |
| `hms_owner@vriesmarcel1972hotmail.onmicrosoft.com` | `HMSOwner!@#` | `Role.Owner`, `Role.Manager` |
| `hms_manager@vriesmarcel1972hotmail.onmicrosoft.com` | `HMSManager!@#` | `Role.Manager` |

As you can see, the `hms_owner` user has both the `Role.Owner` and the `Role.Manager` roles, whereas `hms_manager` only has `Role.Manager`. This means that we can give `hms_owner` additional access to certain features.

## Steps

### Setup authentication in HmsBlazor

To enable authentication in our Blazor app, we need to add a Nuget package to the `HmsBlazor.csproj`. Add the following package to the `<PackageReferences>` node:

```xml
    <PackageReference Include="Microsoft.Identity.Web" Version="3.3.1" />
```

In the `appsettings.json` of the `HmsBlazor` project, add the following section:

```json
  "EntraID": {
    "Authority": "https://login.microsoftonline.com/5076e6b9-cd96-42bb-be9e-b5553205867f",
    "ClientId": "b0dde800-5763-4578-bfef-2df34c312b5e",
    "CallbackPath": "/signin-oidc",
    "ValidateAuthority": true
  }
```

This configuration lets the authentication middleware know that it has to use our preconfigured EntraID tenant and app registration. The `CallbackPath` is where EntraID will send the browser, passing the token after being authenticated. This _must_ match what is configured in the app registration in EntraID.

Now, we need to set up the authentication and authorization middleware, by registering a few services in the `Program.cs` of the `HmsBlazor` project:

Add the following lines just before the line `var app = builder.Build();`:

```csharp
// ...

builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("EntraID"));

// ...

var app = builder.Build();
```

This adds authentication middleware, configured to use the Microsoft Identity framework and configuration that we just added to `appsettings.json`. You will need to add `using` statements to the top of the file to resolve `OpenIdConnectDefaults` and `.AddMicrosoftIdentityWebApp()`:

```csharp
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;
```

Next, we need to tell the application that it has to use the authorization and authentication middleware. Scroll down a bit in `Program.cs` and add the following lines:

```csharp
// these 2 lines already exist
app.UseStaticFiles();
app.UseAntiforgery();

app.UseAuthentication(); // <-- add this
app.UseAuthorization(); // <-- add this

app.MapRazorComponents<App>()
```

The order of these statements are important, so make sure you add them in the spot indicated above.

Now the application is able to perform authentication and you can do authorization checks. But this will not happen automatically. You have to specify which pages should have authorization. We will do this in the next steps.

#### Handling Access Denied

The authorization middleware will redirect to a default page when access is denied. Let's say you require a certain role to access a page. When the user doesn't have this role, the middleware will redirect the user to `/Account/AccessDenied`. We don't have a page in our application yet that handles this route.

Add a page to the `HmsBlazor.Client` project (under `Pages`) named `AccessDenied.razor`. Paste the following contents:

```html
@page "/Account/AccessDenied"

<h3>Access Denied</h3>

<img src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExaml1YnZjaGR6amR5M29nd2Rpem9xcjI4YXFkOWEwaGhuNWxyZDJ2aSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/owRSsSHHoVYFa/giphy.gif" />

<p>
    You are not authorized to access this resource.
</p>

@code {

}

```

### Enforce authentication and authorization

When we want to enforce that an authenticated user accesses the application, we can do two things:

1. Setup a gobal rule to enforce authentication
2. Authorize on a per-page basis

#### 1. Setup a gobal rule to enforce authentication

If you want to force the user to sign in first before they hit the first page of your web application, you can add the following lines to `Program.cs`, just after registering the authentication middleware:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.FallbackPolicy = options.DefaultPolicy;
});
```

This will trigger the authorization pipeline once the user tries to access your app.

#### 2. Authorize on a per-page basis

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

In addition, you would also cleanup the code paths that have to deal with authentication and the `Login` table from the database.

