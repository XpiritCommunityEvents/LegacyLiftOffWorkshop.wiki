# Using smart components

Microsoft has released a package called [Smart Components](https://www.nuget.org/packages/SmartComponents.AspNetCore) that enables us to use AI in our application with only a few additions. This is specifically for ASP.NET core and Blazor applications and it is rather simple to use.

## Adding Smart components to the Solution
To use Smart Components, you start with adding two packages to the `Client` project.

```xml
 <PackageReference Include="SmartComponents.AspNetCore" Version="0.1.0-preview10148" />
 <PackageReference Include="SmartComponents.Inference.OpenAI" Version="0.1.0-preview10148" />
```

Next, you can add the `smart paste button` that is part of the smart components package. We add this to the Reservation Page that we have, where we can enter a new booking. 

We are going to make a change to the `AddReservation` page and we are going to add a smart paste capability to the form. This smart paste capability makes it possible to copy an email from a customer and simply paste the email into the form, resulting in all fields to be populated with the correct values, so we can very easily input the data. This is helpful for our users, since they don't have to parse the email themselves, translating it into a real booking.

``` html
    <SmartPasteButton DefaultIcon on >Paste From Clipboard</SmartPasteButton>
```

Now, for the input types, you can provide a `smart paste context`, so the LLM that is used can interpret the input and infer the required values.
We do this for the fields that are extrractable from an email conversation.
Here are the anotations for the fields:

``` html
  <input @bind="dtpCheckIn" data-smartpaste-description="A date in the format of YYYY-MM-dd if you can't find the year assume current year 2024" />
  <label>Check Out:</label>
  <input @bind="dtpCheckOut" data-smartpaste-description="A date in the format of YYYY-MM-dd if you can't find the year assume current year 2024" />
  <label>Days:</label>
  <input @bind="txtDay" data-smartpaste-description= "Number of days of the stay"/>
  <label>Food Id:</label>
  <input @bind="txtFId" data-smartpaste-description="Id of the food package. 0 if this can not be determined" />
  <label>Customer Name:</label>
  <input @bind="txtCName" data-smartpaste-description="Customer name"/>
  <label>Address:</label>
  <input @bind="txtAdd" data-smartpaste-description="Customer adress" />
  <label>Phone:</label>
  <input @bind="txtPhone" data-smartpaste-description="Customer phone number" />
  ```

We also need to add the configuration to our Azure open AI services. For this we need to add the following to the appsettings.json file.

``` json
"SmartComponents": {
  "ApiKey": "<API key from playground>",
  "DeploymentName": "<deployment name>",
  "Endpoint": "<endpoint from playground>"
}
```
> note this is best done using the command line options we used in lab 4.4 Managing Secrets in .NET. This way you keep your key and API endpoint private and will it be added to a local file you have in stead of this app settings file.

Finally, you make a change to the `Program.cs` file and add the following to activate the smart components AI backend:

``` C#
builder.Services.AddSmartComponents()
       .WithInferenceBackend<AzureOpenAIInferenceBackend>();
```

## Test using an email thread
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

When you paste this email thread with the smart paste option, you should see it is able to fill the fields correctly and find the correct data from the email conversation.

Unfortunately it can not yet find the correct data of an available room and matching foodpackage. For this we need to use some form of Retrievement Augmented Generation (RAG). This is what we can do using Semantic Kernel and is what you will learn in the next Lab.
