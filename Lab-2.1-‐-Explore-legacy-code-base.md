## Objective

In this lab, you will get familiar with the HMS application via Copilot. You will practice some common actions in Copilot that will help you understand the code base and work with it, powered by AI.

> NOTE: This lab assumes you completed [[Lab 1.2 ‐ Setup Codespace|Lab 1.2 ‐ Setup Codespace]] and [[Lab 1.3 ‐ Redeem Copilot coupon|Lab 1.3 ‐ Redeem Copilot coupon]]. This provides you with Copilot in your IDE's

### 🔒 : Sign In to use Copilot

In the previous labs, you installed Copilot in your Codespace. Validate you are automatically signed in with the same GitHub account as the one you used to redeem the Copilot coupon (Lab 1.3)

### :paintbrush: Explain the legacy project

In this exercise you are going to get familiar with the code of the legacy application.

- If Copilot Chat is not yet open, you can open it by clicking the small Copilot icon in the top bar of your Codespace and choosing `Open Chat`. The chat panel will open on the right side of your IDE.

![New Copilot Chat](./images/copilot_open_chat.png)

- Open the project file of the legacy app: `./code/start/legacy/Project_HMS/Project_HMS/Project_HMS.csproj`
- Ask Copilot to explain the current file. Since you have the `Project_HMS.csproj` file open, you'll notice that it has automatically added the file to the context of your chat:

![File as context](./images/copilot_file_as_context.png)

Copilot will explain the structure of this file. You can ask some more questions to explore the application, for example:

```txt
What type of application is this?
```

Or, by opening `BillHistory.cs` and asking some questions about it:

```txt
What does this class define?
Where does its data come from?
Can you explain the calculation in btnCalculate_Click?
```

Navigate around the source files of the legacy `Project_HMS` solution some more and ask some questions to get to know the code.

In later labs, we will leverage the generative capabilities of GitHub Copilot and Azure OpenAI for our modernization.
