# Creating an API for data access and clientside use

## Objectives

In this HOL, you will use the generated razor pages and extract the API for accessing the database. By introducing an API layer, we also get the option to start using the Web Assembly version of the pages we created, making the application less resource intensive on the server and hence making it easier to scale the number of users of your application.

## Generating an API

For this we are again using the OpenAI Playground that we used in the previous labs. You will keep the parameters of the model the same, but we are going to change the system prompt. For the system prompt you are going to use the following instructions:

``` text
You are an AI programming assistant. Follow the user's requirements carefully and to the letter. First, think step-by-step and describe your plan for what to build in pseudocode, written out in great detail. Then, output the code in a single code block. Minimize any other prose. You specialize in extracting ASP.NET API controllers out of Blazor .NET 8.0 pages. The APIs you create are Restful and abstract the dataaccess code you find in the blazor pages. Ensure the results from the queries are mapped to types before returned.

Each user prompt contains the Blazor file from which you extract the API. You respond with no markdown and no explanation.
```

You can see that we now change the prompt to make it only focus on generating an API controller for each file we feed it. Since all current generated pages contain code to acccess the database, we ask it to take that code and make an API for it. By instructing it to create a `restful` API we ensure the API makes use of HTTP directives like `Get`, `Put`, `Post` instead of generating method names for each call.

### Creating an API for AddRooms.razor

We copy all the code that is currently in the `AddRooms.razor` file. And after we hit `enter`, we wait for the response. This response now contains an API controller that we want to host in the Server project.

Create a new folder in the Server project with the name `Controllers`
Add a new file with the name `RoomController.cs` and paste generated results from the Large Language Model in this file and save it.

If there any compilation issues in the generated code, fix them before continuing with the next controller.

### Enabling the Blazor Server to host an API

Now we have the controller code available in the project, but the server project also needs to understand that it is going to host a Web API. We also want the API to contain documentation in the OpenAPI specification format, so tools can use this information to generate code to access the API. For this, we need to make some changes to the project.

### Host the API controllers

In the `Program.cs` file, add the following lines of code:

``` c#
builder.Services.AddControllers();

// ...

app.MapControllers();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode()
    .AddAdditionalAssemblies(typeof(Client._Imports).Assembly);
```

### Add OpenAPI documentation

To add the documentation we need to take the following steps:

Add references in the project file (`.csproj`) to the following two packages:

``` xml
<PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="8.0.11" />
<PackageReference Include="Swashbuckle.AspNetCore" Version="7.0.0" />
```

In the `Program.cs` file add the following statements:

``` c#
using Microsoft.AspNetCore.OpenApi;

...

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

...

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

```

### Testing the Controller

After making these changes, start the blazor application and then navigate to the API, e.g. for our `RoomController.cs` API, we can browse to the location: `https://localhost:7000/api/room` and this wll result in a list of rooms returned as a JSON document.

> **Fixing SQL Injection issues**
The code that we now have, has some serious security vulnerabilities. This has to do with API methods that accept user input from the query string and without checking and validation concatenating it to the SQL statements that are used to access the database. We will address this in later lab, but be aware this is the case and we need to fix this before we would deploy our application!

### Creating subsequent controllers

Now repeat this process for all razor pages that we have in the project, so we have API controllers for each resource that we can access in our application.

### The ReservationController

Once you get to extracting the `ReservationController` from the `Reservation.razor` page, you will notice that it generates methods for all the entities that are retrieved on this page. For example: it will generate a `GetRooms`, `GetFoodPackage` and `GetServicePackages` method because the `Reservation.razor` page retrieves all of this information.

This is duplicate code because you will already have a `RoomController`, `FoodMenuController` and a `ServicePackageController` that manage those entities. This is where your Human Intelligence (HI) has to step in, and clean up the controller a bit.

- Remove the methods that have nothing to do with reservations from the generated controller.

### Extract and deduplicate the entities

Each generated controller will also contain classes that represent the entities that were taken from the page. This is now also duplicate code that we can simplify.

- Move all generated entity classes such as `Room`, `Customer`, `FoodPackage` from the `...Controller.cs` files into their own `<class>.cs` file. Remove any duplicate definitions you encounter.

> 💡 Tip: move them into their own namespace and folder, e.g. `Project_HMS.Entities` in the `Entities` folder.

- Also, you may need to correct up the data types of the generated properties. For example, amounts like `Total`, `Advance` and `Remaining` need to be of type `double`, and `Id` fields must be of type `int`.

### Further cleanup and consolidation

See if you can find more generated code that should be cleaned up or consolidated. Or, if you're happy with the results that OpenAI gave you, leave it as is 😀.

## Rewiring the razor pages

Now we have API controllers, but our razor pages are still working with direct access to the database. In order to make the razor pages use the controllers that we just created we are going to use Copilot in our IDE, since Copilot has much more context about our application and can help us with creating these changes.

> Note: This part of the HOL expects that you have activated your Copilot voucher, so you can use Copilot in the codespace environment. If you have not done so, first revisit [Lab 1.3 Redeem your Copilot Coupon](./Lab-1.3-Redeem-your-Copilot-Coupon.md)

### Prompting Copilot chat to make the required changes

Copilot Chat has the option to reference files when you give it a prompt. We are going to make a very specific prompt for each razor page that we have. The prompt in the chat is as follows:

``` text
convert the file #<blazorpage> and change all the code referring to data access code to use the API that is created in #<controllerclass>
```

In this prompt, we refer to the Blazor page that we want to convert using the `#` symbol. This gives Copilot extra context, and it now knows it needs to make changes to only this specific file. We also pass it in a reference to one or more controllers that we generated in the previous excercise. With this, Copilot knows exactly what code is required to retrieve the same data from the API as the data it is now getting from the data access code that is in the razor pages.

## Change the `AddRooms.razor` to use the API

As described above, open Copilot Chat and give it the following prompt:

``` text
convert the file #AddRoom.razor and change all the code referring to data access code to use the API that is created in #RoomController.cs
```

Next, Copilot will suggest the changes needed and you can click the preview button to see the suggested changes.
Accept the changes and see how it converted the data access code to code that now will use `HttpClient` to access the API controller and then get the data from there.

In order to use this code, we also need to make a few changes, since the `HttpClient` is not yet available as an injected class. For this we are registering this in the `Program.cs` file with the following statements:

``` c#
var baseAddress = builder.Configuration.GetValue<string>("BaseUrl");

// enables HttpClientFactory.CreateClient()
builder.Services.AddHttpClient("HmsApi", 
    client => client.BaseAddress = new Uri(baseAddress));

// registers HttpClient so you can inject one in your components
builder.Services.AddScoped(sp => sp.GetRequiredService<IHttpClientFactory>()
    .CreateClient("HmsApi"));

```

This code retrieves the base URI of the application from the configuration context. This configuration needs to be provided. For this we change the `appsettings.json` file to contain the extra line with the `BaseUrl` configuration. This looks as follows:

``` json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "BaseUrl": "https://localhost:7219"
}
```

Now compile the application and navigate to the `addroom` Blazor component as we did in the previous lab. You should see the exact same page, but the data is now coming from the Web API that we are hosting.

## Finalizing API usage

For all the subsequent razor pages, do exactly the same. Prompt Copilot to make the changes to use the API controllers. If there is a page that requires more than one controller, provide the additional references to the other controllers where the data is to be retrieved from.

> Again, in some cases, you may need to adjust some code, if Copilot missed a few details. So, always inspect and validate what Copilot generates and suggests.

### ⚠️ Special case: Reservation.razor

Again, the `Reservation.razor` page is a special case here, as it uses data from multiple entities. In this case, you will need to reference more than one API controller so that Copilot knows which API's it has available to replace the code. Mention all these controller files in your prompt when converting `Reservation.razor`:

- `ReservationController.cs`
- `RoomController.cs`
- `CustomerController.cs`
- `FoodMenuController.cs`
- `ServicePackageController.cs`
- `BillHistoryController.cs`

Probably, Copilot will misunderstand one method in the `Reservation.razor` page: the `textbox1_Changed()` handler wants to search a room by filtering on category and Copilot thinks it can send the filter SQL query to the API. That is not possible and also unwanted. Your converted code may look something like this:

```csharp
    private async Task PopulateGridView(string sql)
    {
        try
        {
            rooms = await Http.GetFromJsonAsync<List<Room>>($"api/Room?sql={sql}");
        }
        catch (Exception exc)
        {
            Console.WriteLine("Error: " + exc.Message);
        }
    }

    private async Task textBox1_TextChanged(ChangeEventArgs e)
    {
        string sql = $"select * from Room where Category like '{txtAutoSearch}%';";
        await PopulateGridView(sql);
    }
```

What we actually need here, is some sort of `search` endpoint on the `RoomController.cs` where we can filter rooms by category.

After replacing the code in `Reservation.razor`, select the block of code that is not entirely correct yet. Now you can ask Copilot to fix this:

```txt
Convert the code in #selection to a new method in #RoomController.cs and replace the call in #Reservation.razor with a HTTP call to this new API
```

Copilot will come up with some suggestions you can incorporate in `RoomController.cs` and in the `Reservation.razor` page to fix this situation. Something like the following:

**RoomController.cs**

```csharp
[HttpGet("search")]
public ActionResult<IEnumerable<Room>> SearchRooms(string category)
{
    var sql = $"select * from Room where Category like '{category}%';";
    var ds = dataAccess.ExecuteQuery(sql);
    var rooms = ds.Tables[0].AsEnumerable().Select(row => new Room
    {
        RId = row.Field<int>("RId"),
        Category = row.Field<string>("Category"),
        IsBooked = row.Field<string>("IsBooked"),
        RoomCost = row.Field<double>("RoomCost")
    }).ToList();
    return Ok(rooms);
}
```

**Reservation.razor**

```csharp
    private async Task textBox1_TextChanged(ChangeEventArgs e)
    {
        try
        {
            rooms = await Http.GetFromJsonAsync<List<Room>>($"api/Room/search?category={txtAutoSearch}");
        }
        catch (Exception exc)
        {
            Console.WriteLine("Error: " + exc.Message);
        }
    }
```

## Conclusion

We now used **OpenAI** to first generate our controller classes and then used **Copilot** to make the code changes we need to use the API. We now have our application using a multi-tier architecture, where the UI is rendered on the server, to retrieve data or modify data we use an API that is hosted on the server and we now have a web application that uses less resources than using a Citrix server or Azure virtual Screens to host our Windows Screens application. Giving us scalability and much cheaper hosting than we had in the past.

We also saw that using AI for code conversion can be an iterative process, where it doesn't get everything completely right on the first try. But with some refinements, we achieved an acceptable result for the next phase.