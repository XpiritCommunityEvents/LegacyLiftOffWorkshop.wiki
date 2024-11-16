# Adding AI capabilities in your application

## Objectives

In this lab, you are going to add a very useful capability to the application that is going to use a LLM to help fill in a form for making reservations.

By now, you have seen how we can use LLM's to help us convert existing software into new modern software that can even run in the cloud. But with the same models we can also augment our applications and make them "smarter".

## Adding AI capabilities using Semantic Kernel

We are going to make a change to the `AddReservation` screen and we are going to add a smart paste capability to the form. This smart paste capability makes it possible to copy an email from a customer and simply paste the email into the form, resulting in all fields to be populated with the correct values, so we can very easily input the data. This is helpful for our users, since they don't have to parse the email themselves, translating it into a real booking.

The way we do this, is by using a C# library called [`Semantic Kernel`](https://www.nuget.org/packages/Microsoft.SemanticKernel), that makes it very easy to incorporate the features we used during our previous labs into your application.

With `Semantic Kernel`, we are going to parse an email text, provide a system prompt with instructions to get data that we can bind to our form.

You add Semantic Kernel simply by adding the following NuGet Packages to the project:
``` xml
   <PackageReference Include="Microsoft.SemanticKernel" Version="1.25.0" />
``` 

### Providing the prompt

We are going to use the following system prompt:

``` text
You are an AI assistant that takes customer emails and converts them to a JSON structure that contains the datapoints you find in the email. The JSON structure looks as follows:
{
    "checkInDate": "Check in Date in dd-MM-yyyy format",
    "checkOutDate": "Check out date in dd-MM-yyyy format",
    "FoodPackage": "Requested Food Package Id",
    "RoomType": Requested Room Type,
    "Name": "Customer full name",
    "Address": "Customer address",
    "PhoneNumber": "Customer phone number, preferred cell phone if available",
    "Total": "total cost of the booking in USD",
    "AdvancePayment": "Advance payment made at time of booking in USD",
    "Remaining": "Remaining payment to be done at checkin in USD"
}
```

The user prompt will contain an email conversation that we can get from the clipboard, when we click a button that we call "smart paste".

You can test this prompt using the playground and feed it the following email conversation:

``` text
From: Marcel de Vries <mdv@hotmail.com> 
Sent: 22 October 2024 21:34
To: Reservations <reservations@thedixon.co.uk>
Subject: Re: I like to make a reservation

Sufia, 
Absolutely, my wife is vegetarian, I am good with anything.
One note, I am quite tall so it would be great if you can accomodate us a room with a larger bed.

We land at Heathrow around noon and will travel to the hotel. If the rooms are not ready, we will drop our bags and check in later. Of course it would be awesome if at least one room would be available so we can freshen up.

Thanks 
Marcel de Vries
+31645113251 

Sent from Nine
________________________________________
From: Reservations <reservations@thedixon.co.uk>
Sent: Monday, October 21, 2024 4:15 PM
To: MDV@HOTMAIL.COM
Subject: Re: I like to make a reservation

Dear Mr Devries,
 
Greetings from the Dixon Tower Bridge, Autograph Collection.
 
Thank you for inquiries to stay in our hotel.

May I request for your approximate arrival time in the hotel, and I can note it in the booking to ensure a smooth arrival for you.

Also can you provide some information about your food preferences, since our rooms include a meal every night.
 
Below, I have provided some information about our hotel, which I hope you will find useful prior to your stay with us.
 
•	Check in time is at 03:00 pm
•	Checkout time is at 11:00 am
•	Early check in is subject to availability on the day of arrival however we always try our very best to accommodate an earlier check if possible. We do recommend if you would like to confirm an early check in is to pre book from the night before if we have availability.
•	To arrange a transfer, please advise us 72 hours in advance and my colleagues from the reception team will be more than happy to assist with these arrangements for you. They will require your complete flight details so they can quote the appropriate costs to you.
 
Please do let us know if there is anything else we can further assist prior to your arrival.
 
We are looking forward to Welcome you soon at The Dixon!

Warm Regards
Sufia
T +44 (0) 203 959 2900
reservations@thedixon.co.uk  |  thedixon.co.uk
The Dixon, 211 Tooley St, London SE1 2JX
 
  
Disclaimer
This e-mail and any attachments hereto are strictly confidential and intended solely for the addressee. It may contain information which is privileged. If you are not the intended addressee, you must not disclose, forward, copy or take any action in relation to this e-mail or attachments. If you have received this e-mail in error, please delete it and notify postmaster@dominvsgroup.com
________________________________________
From: Marcel de Vries <mdv@hotmail.com> 
Sent: 22 October 2024 21:34
To: Reservations <reservations@thedixon.co.uk>
Subject: I like to make a reservation

L.s., 
Next week Saturday we are traveling to London and we would like to stay at your hotel. I am traveling with my wife.
The plan is that we stay for two days. 

We land at Heathrow around noon and will travel to the hotel. If the rooms are not ready we will drop our bags and check in later. Of course it would be awesome if at least one room would be available so we can freshen up.

Thanks 
Marcel 

Sent from Nine
```

The result should be a json string where there are no values for the properties `FoodPackage` and `RoomType`

In order for the AI to know how to select a Food Package or a Room Type, we need to provide it this information. We can put it into the prompt, but we can also use the concept of plugins, where semeantic kernel will call functions for data it does not know how to retrieve.

### Creating plugins to solve parts of the data

In order to select the correct food package, we need to first query the database what food packages are available and then have the LLM decide which food package fits best for this customer request. To create such a function, you can create a C# function that will be called by Semantic Kernel automatically. We start by creating a class with a primary constructor, that will get the required parameters injected using dependency injection.
The class looks as follows:

```c#
 public class HotelPlugin(DataAccess.DataAccess Da, IConfiguration configuration)
 {
     private DataAccess.DataAccess Da { get; } = Da;
     private IConfiguration configuration { get; } = configuration;
 }
 ```

Next we are adding our plugins that can get the data from the database to provide the correct values for the food package and the room type.

We start with the Foodpackage selection. For this we create a fuction that will select the data from the database that contains all available food packages and we are using the LLM model to make a selection out of that list, based on wha tit knows about the customer from the email conversation pasted from the clipboard.

The function looks as follows:

```c#
     [KernelFunction,
      Description("returns the food package ID, based on the food preferences of the customer")]
     [return: Description("The food package ID")]
     public async Task<int> SelectFoodPreference([Description("The food preference of the customer")] string preferedFood)
     {
         string fdsql = "select FId, FName from FoodPackage;";
         DataSet ds2 = Da.ExecuteQuery(fdsql);
         string availablePackages = "";
         foreach (DataRow row in ds2.Tables[0].Rows)
         {
             availablePackages += $"Fid: {row["Fid"]} , Food Package: {row["FName"]}\n";
         }
         //now we have available food packages in the form:
         //Fid:11, Food Package:Rice+Chicken
         //Fid:12, Food Package:Rice+Beef
         //Fid:13, Food Package:Rice+Shrimp
         // we use this to let the LLM decide which package matches best for this customer, given their food preference.
         string systemPrompt =
          $"""
          You are tasked with selecting a food package based on the customers food preference. You must make a choice and you only return the Fid number as an integer that matches the package you selected. The food packages available are:
          {availablePackages}
          Respond with only the number as an integer value, no markdown or other markup!
          The next user prompt will contain the customers food preference.
          """;
         ChatMessageContent result = await GetResultFromLLM(preferedFood, systemPrompt);

         int parsedResult = int.Parse(result.Content);
         return parsedResult;
     }
```

We can do the same for selecting the correct room type, based on what we know from the customer. For this we can create a plugin that takes the details and from there determines what the best hotel room would be for them.

This function works more or less the same: it retrieves room type information from the database and it takes the input with details about the customer. Based on this it returns the best match room ID that is available.

```c#
  [KernelFunction,
Description("returns the room  ID of an available room based on the details we know about the customer")]
 [return: Description("The room ID")]
 public async Task<int> SelectRoomPreference([Description("The details about what we know about the customer that would influence the selection of a room type")] string customerdetails)
 {
     string roomsql = "select rID, Category from Room where IsBooked='No'";
     DataSet ds2 = Da.ExecuteQuery(roomsql);
     string availableRooms="";

     foreach (DataRow row in ds2.Tables[0].Rows)
     {
         availableRooms += $"Room ID: {row["rID"]} , Room type: {row["Category"]}\n";
     }
     //now we have available room types in the form:
     //Room ID:11, Room Type:Single
     //Room ID:14, Room Type:Double King
     //Room ID:16, Room Type:Double
     // we use this to let the LLM decide which package matches best for this customer, given their food preference.
     string systemPrompt =
      $"""
      You are tasked with selecting a room based on the information we have about the customer. 
      You must make a choice and you only return the Room ID number as an integer that matches 
      the room you selected. The rooms  available are:
      {availableRooms}
      Respond with only the number as an integer value, no markdown or other markup!
      The next user prompt will contain the details about the customer.
      """;
     ChatMessageContent result = await GetResultFromLLM(availableRooms, systemPrompt);

     int parsedResult = int.Parse(result.Content);
     return parsedResult;
 }
```

Now both functions make use of a method called GetResultFromLLM and we pass it in the details where the model can make its selection and return the selected option. This function will set up a chat history that includes a system prompt and the user prompt.

This function looks as follows:

```c#
private async Task<ChatMessageContent> GetResultFromLLM(string userPrompt, string systemPrompt)
{
    var history = new ChatHistory
              {
                  new(AuthorRole.System,systemPrompt),
                  new(AuthorRole.User,userPrompt)
              };

    string deploymentName = configuration.GetSection("OpenAI").GetValue<string>("Model");
    string endpoint = configuration.GetSection("OpenAI").GetValue<string>("EndPoint");
    string apiKey = configuration.GetSection("OpenAI").GetValue<string>("ApiKey");

    var kernel = Kernel.CreateBuilder()
               .AddAzureOpenAIChatCompletion(deploymentName, endpoint, apiKey)
               .Build();

    var chatCompletionService = kernel.GetRequiredService<IChatCompletionService>();
    var settings = new OpenAIPromptExecutionSettings { ToolCallBehavior = ToolCallBehavior.AutoInvokeKernelFunctions };
    var result = await chatCompletionService.GetChatMessageContentAsync(history, settings, kernel);
    return result;
}
```

Now that we have the functions available to get the data from the database, next we need to use Semantic Kernel to retrieve the data from an email thread the hotel has had with the customer.

### Create a class that handles the AI interaction

We want to call a method that gets the data from the clipboard and then uses semantic kernel to get the data back so we can bind this in the UI.

We create a new class for this that takes care of all the AI interaction and setting up the Semantic Kernel in such a way that it will invoke the functions we just created. the class contains the system prompt that we will use in the function call to map the data.

Create a new class that looks as follows:

```c#
    public static class Reservations
    {
        static string systemPrompt =
        """
        You are an AI assitant that takes customer emails and converts it to a json string that contains the datapoints you find in the email. The json structure looks as follows:
        {
            "checkInDate": "Check in Date in dd-MM-yyyy format",
            "checkOutDate": "Check out date in dd-MM-yyyy format",
            "FoodPackage": "Requested Food Package Id, must be a number. if not found use 0",
            "RoomType": Requested Room Type, must be a number when not found use 0,
            "Name": "Customer full name",
            "Address": "Customer address",
            "PhoneNumber": "Customer phone number, prefered cell phone if available",
            "Total": "total cost of the booking in USD",
            "AdvancePayment": "Advance payment made at time of booking in USD",
            "Remaining": "Remaining payment to be done at checkin in USD"
        }
        You only return the json string, no markdown or other markup!
        """;
    }
```

In the prompt you see that we instruct the LLM to retieve the data from any conversation that you migth have had with a customer. We also instruct it to set a value to a default when it can not find the data. We ask it to return a json string, since that is easy to convert to a class that contains the data and we can return this back to the caller. This data can then be used to databind to fields.

Now we add a function that we call `GetFieldMappingFromClipboard` that takes in the clipboard text and the configuration system that we get from dependency injection. we need th configuration system so we can retrieve the values for the `Model`, the `EndPoint` and the `ApiKey`

The function looks as follows:

```c#
 public static async Task<PasteResult> GetFieldMappingFromClipboard(string clipboardText,  IConfiguration configuration)
 {
     string deploymentName = configuration.GetSection("OpenAI").GetValue<string>("Model");
     string endpoint = configuration.GetSection("OpenAI").GetValue<string>("EndPoint");
     string apiKey = configuration.GetSection("OpenAI").GetValue<string>("ApiKey");

     var builder = Kernel.CreateBuilder()
                            .AddAzureOpenAIChatCompletion(deploymentName,
                                                          endpoint,
                                                          apiKey);
     builder.Services.AddSingleton<IConfiguration>(configuration);
     builder.Services.AddScoped<DataAccess.DataAccess>();
     builder.Plugins.AddFromType<HotelPlugin>();

     var kernel = builder.Build();

     var history =  new ChatHistory
               {
                   new(AuthorRole.System,systemPrompt),
                   new(AuthorRole.User,clipboardText)
               };
     var chatCompletionService = kernel.GetRequiredService<IChatCompletionService>();
     var settings = new OpenAIPromptExecutionSettings { 
         ToolCallBehavior = ToolCallBehavior.AutoInvokeKernelFunctions ,
         Temperature = 0.1,
         TopP = 0.1,
         MaxTokens = 4096
     };
     var result = await chatCompletionService.GetChatMessageContentAsync(history, settings, kernel);
     // ensure the json string does not contain any markdown, since it is sometimes ignored in the respose.
     var resultingJson = result.Content.Replace("json", "");
     resultingJson = resultingJson.Replace("```", "");
     
     var aiPasteResults = JsonConvert.DeserializeObject<PasteResult>(resultingJson);
     return aiPasteResults;
 }
 ```

You see in the configuration of the kernel, we pass in the same settings as we used in the AI playground.

Now, the thing with these models is that they not always return the same data and although we instructed to return just the json string, it still sometimes adds the markdown characters to the returned string. To remove this, you see calls to `string.Replace`, so we ensure the string is stripped from any unwanted markdown, when we try to map it to a class.

The class we map the data to looks as follows:

```c#
public class PasteResult
{
    public string CheckInDate { get; set; }
    public string CheckOutDate { get; set; }
    public int FoodPackage { get; set; }
    public int RoomType { get; set; }
    public string Name { get; set; }
    public string Address { get; set; }
    public string PhoneNumber { get; set; }
    public string Total { get; set; }
    public string AdvancePayment { get; set; }
    public string Remaining { get; set; }
}
```

### Calling Semantic Kernel to provide results

To handle the click event on the "smart paste" button to paste the clipboard email conversation, we then call the previously created function.

``` C#
    private async Task btnPasteOnclick()
    {
        clipboardText = await clipboard.ReadTextAsync();
        var result = await Reservations.GetFieldMappingFromClipboard(clipboardText, Configuration);
       
        dtpCheckIn = result.CheckInDate;
        dtpCheckOut = result.CheckOutDate;
        txtFId = result.FoodPackage.ToString();
        txtRId = result.RoomType.ToString();
        txtCName = result.Name;
        txtAdd = result.Address;
        txtPhone = result.PhoneNumber;
        txtTotal = result.Total.ToString();
        txtAdv = result.AdvancePayment.ToString();
        txtRemaining = result.Remaining.ToString();

    }
```

This method is bound to the button, using the razor syntax in the blazor page.
The button definition looks as follows:

```html
    <button @onclick="btnPasteOnclick">Paste From Clipboard</button>
```

## Test the implementation

Now we want to test if we can get a booking inserted with a simple smart paste option.
For this, use the following email conversation to see if it works:

Use the previous shared email text. Select the text and put it on the clipboard. Now click the button Smart Paste that you created and see if the fields are filled out in the form according to your expectations.

You can expect that a room of type `King` is selected, since it has a larger bed, and that the food option for a vegetarian is selected. That the check in date is Saturday 26th and check out date 28th. The telephone number should contain the cell phone number that is in the signature of Marcel.

You can test various types of rooms or food packages, by adding or removing rooms from the database using the blazor UI or making changes to the email conversation.

## Using smart components

Microsoft has released a package called [Smart Components](https://www.nuget.org/packages/SmartComponents.AspNetCore) that takes a similar approach as what we just created ourselves. This is specifically for Blazor applications and it is rather simple to use.

To use Smart Components, you start with adding two packages to the `Client` project.

```xml
 <PackageReference Include="SmartComponents.AspNetCore" Version="0.1.0-preview10148" />
 <PackageReference Include="SmartComponents.Inference.OpenAI" Version="0.1.0-preview10148" />
```

Next, you can add the `smart paste button` that is part of the smart components package.

``` html
<smart-paste-button>Smart paste</smart-paste-button>
```

Now, for the input types, you can provide a `smart paste context`, so the LLM that is used can interpret the input and infer the required values.

So for the `CheckIn` and `CheckOut` dates, you can add the following additional context using the `data-smartpaste-description` attribute:

``` html
data-smartpaste-description="A date in the format of YYYY-MM-dd if you can't find the year assume current year 2024"
```

Finally, you make a change to the `Program.cs` file and add the following to activate the smart components AI backend:

``` C#
builder.Services.AddSmartComponents()
       .WithInferenceBackend<AzureOpenAIInferenceBackend>();
```

Now try this and check if you can get the same results with this implementation. You will see that it is not so advanced to also get you the room and food package, since it does not know how to get to that data.

@@TODO, Check if you can add functions like with semantic kernel.
