## Objective

In this Hands-On Lab, you will learn how to navigate GitHub, create a new issue and obtain your own GitHub repo with the code for these hands-on labs. You will be working on your own repo in the following labs.

> We recommend that you keep a tab open with this Wiki at all times, and perform the steps below in a separate tab or browser window.

## Steps

### Step 1: :compass: Find the right repository and create an issue

In order to go through the hands-on labs, you will need your own repository. This way, you can freely explore and try out new things without fearing that you will break things for other people.

We have created a [template repository](https://github.com/XpiritCommunityEvents/LegacyLiftOffWorkshop/) in our Xpirit Community Events organization. This organization is a GitHub Enterprise organization with all features you will need enabled. In the following steps, we will create a copy of the repository for you. This copy, which will still exist in our Xpirit Communities organization, will be called `attendeello-<YourGitHubHandle>`. All the rest of the exercises will be done in this repository.

Next to the GitHub Repo that will be created for you, an Azure AAD account will also be created on our Azure Subscription, and a dedicated resource group, where you can deploy your Azure Resources later on in this workshop.

To get you repository and Azure environment created, you need to create an issue in our [template repository](https://github.com/XpiritCommunityEvents/LegacyLiftOffWorkshop/).

   - Go to [https://github.com/XpiritCommunityEvents/LegacyLiftOffWorkshop/](https://github.com/XpiritCommunityEvents/LegacyLiftOffWorkshop/)
   - In the top menu, click `Issues`
   - Click on the green `New ssue` button on the right
   - Open a new issue from the 'Signup' template by clicking the 'Get Started' Button or the `Open a blank issue` link.

   ![](./images/newissue.png)

   - When you use the Signup template, there is already information pre-filled, like Labels, Assignees and some description.
   - Give it a title and give a brief introduction of yourself in the description
   - Mention `@roycornelissen` and/or `@vriesmarcel` in the description
   - Click `Submit new issue`

### Step 2: :hourglass: Wait for your issue to be closed

Your moderators will monitor the incoming issues and close them. By closing them, a GitHub workflow will provision a copy of the repo for you to work on and Azure resources where you will deploy your applications.

The workflow will create a repository called `attendeello-<YourGitHubHandle>` in our organization. It will give your user admin rights to this repository, and it will create an Entra ID account called the same as your GitHub handle.

We will go into much more detail on how you can create automation workflows in GitHub using GitHub Actions.
If you are already interested in what this workflow does, navigate to the `.github/workflows` folder and open the workflow file `provision-env.yml`. We will explain how to create these types of workflows yourself in one of our next labs.

### Step 3: :+1: Accept your invitation

   - After your repository has been provisioned, you should receive an invitation in your inbox. It will be in your email and also in the notifications (📥 icon top right, next to your profile picture).
   - Accept the invitation labeled `Invitation to join XpiritCommunityEvents/attendeello-<YourGitHubHandle> from ...`

By clicking the `Accept invitation` button, you will be granted `Admin` permissions _to your own repo_ and you will navigate to its homepage. Your repository can be found at: `https://github.com/XpiritCommunityEvents/attendeello-<YourGitHubHandle>`.

Browse around in your repository for a bit to get familiar with its structure.
