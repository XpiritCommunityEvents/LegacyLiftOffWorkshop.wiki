## Objective

> TODO @roycornelissen: uitkleden tot introductie


In this lab, you will get familiar with the Globoticket application via Copilot. You will practice some common actions in Copilot that will help you understand the code base and work with it, powered by AI.

> NOTE: This lab assumes you completed [[Lab 1.0 ‐ Redeem Copilot coupon|Lab 1.0 ‐ Redeem Copilot coupon]]. This provides you with Copilot in your IDE's

### Completion 0: 🔒 : Sign In to use Copilot
In the previous lab, you installed Copilot in your Codespace. Validate you are automatically signed in with the same GitHub account as the one you used to redeem the Copilot coupon (Lab 1.0)

### Completion 1: :paintbrush: Creation of Content
In this exercise you are going to create some new content to a static database with the use of Copilot. The static database contains events that are sold on the internet and we like to have some more test data. Normally you would copy and paste the code in this file and make some changes. Let's see if Copilot can help us being more productive. 

1. Select `catalog/Infrastructure/Database.cs`
2. On `line 58`, press <kbd>enter</kbd>
2. Press <kbd>tab</kbd> to add extra events to the database

### Completion 2: :file_folder: New Property in a different file
We are going to add the birth date to the artist class. For this we need to add a new property to an existing class and update all existing code that uses this class and properties. This is something that is a tedious and repetitive job, can we nearshore this to Copilot?


1. In the root of the catalog service, go to the definition of the `Artist` class
2. Add property `DateTime BirthDate`
3. Go back to `Database.cs`
4. In the initializers for the artists, set your cursor before the closing `)`
5. Press <kbd>tab</kbd> to complete the initialisation of `BirthDay` in all `Artist` objects

### Completion 3: :new: New Method
Now we would like to extend our functionality so that we can accept new events from an external system. For this we need to expand our REST API. 

Let's see if Copilot can help us write this new functionality by providing this intent in a comment. 

1. Select `catalog/Controllers/EventController.cs`
2. Before the closing `}`, press <kbd>CTRL</kbd>/<kbd>Cmd</kbd>+<kbd>I</kbd> to open Copilot inline chat
3. Tell Copilot to generate a HttpPost method. Use the following prompt: "We want to accept new events in the REST Api and save it to the database"
4. Copilot will provide you with suggestions. Chat with Copilot to generate the code you need. 
5. Ignore any compile errors, you don't have to finish the rest of the code now

### Completion 4: :barber: Consistency of Style
We can also use Copilot to be more consistent. It learns from styles in your codebase and presents suggestions.

1. Select `catalog/Controllers/EventController.cs`
2. Inside `GetAll()` type `_logger` and press <kbd>tab</tab> to complete
3. Change content with `---` and press <kbd>tab</kbd> to complete
4. Type `_logger` ... in `Post()` and press <kbd>tab</kbd> to complete
5. Notice that Copilot learned your preferred logging formatting

### Comments to Code: :memo: Writing documented code - 1
Copilot can be given more context, so it will generate better results for you. This is done by adding comments to the code that describes what we our intent is what we want to write. After typing the documentation, Copilot will then  use this as context and write better code for you. Lets try this: 

1. In `catalog/Controllers/EventController.cs`, type after line 40 a line of comment that contains the following: `// method for getting events by artist` now press <kbd>enter</kbd>
2. Copilot will now generate the method as a suggestion that you can accept with the key <kbd>tab</kbd>

### Comments to Code: :memo: Writing documented code - 2

Lets verify this is common behavior and not a lucky shot ;-)

1. In `catalog/Controllers/EventController.cs`, find the `GetById` method
2. On the empty line before the `return` statement, type `// return NotFound if evt is null` <kbd>enter</kbd> and let Copilot generate the code


### Code to Comment: :tada: Generating comments from code - 1
In the EventController class goto the the method `GetAll()` and we want to add a good comment for this method describing what it does.

1. Select the method and press <kbd>CTRL</kbd>+<kbd>I</kbd> and type `/doc` and watch Copilot suggest you the comment for your code. It understands you want to add comment to a method and it will use the lines of the method as context and generate it for you.

### Interaction 1: :mortar_board: Explain the selected code
We can also use Copilot to explain a codebase. What is it that we see here in human language?

1. Open `ordering/Controllers/OrderController.cs`
2. Right click in the editor, choose `Copilot > Explain this`
3. Alternatively, use Copilot chat and ask it to explain the code, e.g.
4. By typing `@workspace` you can ask questions about the open files
6. To only talk about the current file you can ask
```
> Can you explain the selected file?
```

### Interaction 2: :mag: Find where actions take place in the codebase 
Copilot can help you navigate your code. For this you can use Copilot chat and use the `/workspace` command to express you want an answer in the context of the whole solution.

You can now ask it questions about the codebase. e.g. `can you tell me where an order is submitted to the database`. 

Copilot will tell you this takes place in the `SqlOrderSubmissionService` and point out the method.

### Interaction 3: :test_tube: Generate unit tests

If you want to write Unit Tests, just to validate the code you have, Copilot can do that for you.

1. Select the `SubmitOrder` method in `OrderController.cs`
2. Ask Copilot to generate unit tests for the selected method

```
Can you create unit tests for the selected file?
```

### Interaction 4: :toolbox: Fix This

It can also help in fixing issues.

1. Open `catalog/Repositories/EventRepository.cs`
2. Add some wrong code:

> Note the incorrect `a.Id == name`, which is deliberately put in there

```
    public Task<Artist> GetArtistsByName(string name)
    {
        var artist = Database.Artists.FirstOrDefault(a => a.Id == name);
        return Task.FromResult(artist);
    }
```

3. Right click, `CoPilot -> Fix This`

### Interaction 5: :memo: Generate Docs

And write the documentation

1. Select a piece of code
2. Right click, `CoPilot -> Generate Docs`

### :man_technologist: Using Copilot as your pair programmer

You can use Copilot as a real buddy while coding. e.g. when you want to verify the email adress before we are sending an email. Just ask your friend Copliot, can you provide me the code to verify this email adress is correct?

As in a normal conversation, you get the response,but you want to be more specific. Now you ask it, can you change this to only accept `.com` addresses.

A conversation can be
- I want to verify a string input if this is an email address. can you give me the regex?
- can you limit it to only.com?
- and only company addresses
- no, just ignore live and gmail

Copilot chats with you and makes modification as you go. Be careful! It matters which file is open at the time of asking. Copilot uses all open files to determine the context and make appropriate suggestions. If it is a C# file, it will generate C# otherwise, depending on the context, it might choose something else.
