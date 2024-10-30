## Objective

The objective of this Hands-On Lab is to get you familiar with GitHub Codespace and to set up a Codespace for your repository with specific extensions and configurations. You can then use this codespace to work on the exercises in the next Labs. :hammer:

## Steps

### Step 1: :computer: Create a codespace in your repository

First we are going to create a plain vanilla :icecream: Codespace that you can use to get familiar. The base image that is used to create a Codespace.

Each Codespace you create is hosted by GitHub in a Docker container, running on a virtual machine. You can choose from a selection of virtual machine types, from 2 cores, 8 GB RAM, and 32 GB storage, up to 32 cores, 64 GB RAM, and 128 GB storage.

By default, Codespaces are created from an Ubuntu Linux image that includes a selection of popular languages and tools, but you can use an image based on a Linux distribution of your choice and configure it for your particular requirements.

- Navigate to your own repository on the URL https://github.com/XpiritCommunityEvents/attendeec2c-[yourhandle]. 
- Locate the "Code" tab near the top menu. Next to Codespaces, click the "..." and choose "New with options".

   ![Step 2](./images/newwithoptions.png)

- Keep the defaults, but change the machine type to "4-core" and click "Create Codespace".

Your Codespace is being created. After a few minutes, you will be able to see your Codespace in the browser.

### Step 2: :wrench: Install Extensions

Now that we have a Codespace, we need to make it our own and configure your Codespace to your needs. We do this by adding extensions to the codespace environment. To ensure we get the same extensions installed every time we start a codespace we need to make this part of the codespace definition. This is done by adding them to the `devcontainer.json` file.

- Go to the extensions tab on the left side and search the marketplace for GitHub Copilot. Install this extension.
- After installation, stay on the extensions page, and click the "cog" (:gear:) icon. Choose "Add to devcontainer.json".
   ![Step 5](./images/addtodevcontainer.png)
- Repeat these steps for the following extensions: 
	- GitHub Copilot Chat
	- GitHub Actions

### Step 3: :white_check_mark: Verify Extension Installation

Let's make sure that the extensions we added, are indeed added. When you add extensions to the configuration file, this is noted as Infrastructure as Code. To check this follow these steps.

- In the files section of your Codespace, navigate to the `.devcontainer` folder and open the `devcontainer.json` file. Check under the "extensions" section to ensure that the extensions are added.

> Add the IDs of extensions you want installed when the container is created.

```json
	"extensions": [
		"ms-dotnettools.csdevkit",
		"ms-vscode.powershell",
		"humao.rest-client",
		"GitHub.copilot",
		"GitHub.copilot-chat",
		"github.vscode-github-actions"
	]
```

### Step 4: :cloud: Install addtional tools and features

You cannot only add additional extensions, you can also add additional tools and features in the container itself. Because we are going to work with Azure, we want to install the Azure CLI as well. To do this follow these steps:

- Open the command bar by pressing <kbd>CTRL</kbd>+<kbd>P</kbd>. (You can also click the name of the Codespace in the left bottom corner to get the command bar)
- Type `>` in the command bar and choose `Codespaces: Add dev container configuration files...`.
- Select `Modify your existing configuration`.
- Choose `Azure CLI`.
- Can you think of more features / tools?
	- :bulb: Press <kbd>CTRL</kbd>+<kbd>P</kbd> and look for `Add Dev container configuration files` | Modify Active configuration and browse the available tools.  

### Step 5: :floppy_disk: Save and Rebuild

After making the necessary changes to your dev container configuration, follow these final steps:

- Save the `devcontainer.json` file.
- Commit and sync the changes to your repository.
- Rebuild the container by opening the command bar and selecting `Codespaces: Rebuild container`.

By completing these steps, you have successfully set up your Codespace with the desired configuration, including the installation of the Azure CLI. Your Codespace is now ready for use, and the configuration will be applied to new Codespaces in the future.

## Recommended Bonus: :trophy: Create a new codespace from your devcontainer.json

Now that you have setup a codespace with all extensions installed, try out the power of Codespaces assuming you are a new developer on the team.

- Delete the codespace you have.
- Repeat the steps in step 1, where you create a new codespace.
- Validate the newly created codespace contains all the extensions you placed in the configuration.

Imagine a new developer joining the team and hitting the ground running, because there is no [yak shaving](https://en.wiktionary.org/wiki/yak_shaving) involved getting to the first commit :rocket: