***
* [[Requirements| Windows-installation#Requirements]]
* [[Install the VISEO Bot Maker| Windows-installation#Install-the-VISEO-Bot-Maker]]
***

The framework can be installed on Windows, but it has been designed for Unix Systems. For this reason, some functions may not be available as, for example, to connect to certain conversational platforms. 


# Requirements

Make sure you have [7-zip](https://www.7-zip.org/) or equivalent installed.
We recommend downloading the Windows Binary (.zip) of these programs:

* **[nodejs]** Download [from here](https://nodejs.org/en/download/).

* **[git]** Download [from here](https://git-scm.com/download/win).

* **[wget]** Download from SourceForge, for example [this](http://downloads.sourceforge.net/gnuwin32/wget-1.11.4-1-bin.zip).

If you plan to create a chatbot with Microsoft BotBuilder, we recommend to install the bot emulator (use it with ngrok) in order to test your bot locally:

* **[bot emulator]** You can [follow these instructions](https://docs.microsoft.com/fr-fr/azure/bot-service/bot-service-debug-emulator?view=azure-bot-service-4.0).

<br>

# Install the VISEO Bot Maker

The VISEO Bot Maker relies on a [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

<img src="https://raw.githubusercontent.com/wiki/NGRP/node-red-viseo-bot/img/doc/installation-windows-0.gif?raw=true" alt="VISEO Bot Maker installation" align="right">

1. Start creating a folder for the Framework named `VBM`
2. Add a `bin` folder inside.
3. Unzip and rename the programs you've downloaded (`nodejs`, `git` and `wget`) in the `bin` folder.
4. Create a `projects` folder in `VBM`.
5. Download the [core project](https://github.com/NGRP/node-red-viseo-bot). Unzip it in `VBM`, and rename it `framework`.
6. In the `framework` folder, open a terminal (`shift` + `right click`, "Open a PowerShell window here"), and run:

```bash
npm install
```

The **framework** folder will contain : 

* [[img/doc/folder.png|Folder]] `conf` : configuration files for Node-RED and the framework
* [[img/doc/folder.png|Folder]] `node_modules` : all the installed nodes (`node-red-viseo-contrib` and packages)
* [[img/doc/file.png|File]] `start.sh` or `start.bat` is used to launch any bot when configured
* [[img/doc/file.png|File]] `package.json` contains all the targeted nodes
* ...

At the end of the 6th step, you should have your folders organized according to above tree structure.

***

# Creating a project

Your projects are located in your `VBM/projects` folder. There are two possible ways to install your project: 
- Solution A: [[from the UI|Windows-installation#Solution-A-From-the-UI]]
- Solution B: [[using git manually|Windows-installation#Solution-B-using-git-manually]]
- Solution C: [[migrating from an older version of the VISEO Bot Maker|Windows-installation#Solution-C-migrating-from-an-older-version-of-the-VISEO-Bot-Maker]]


## Solution A: From the UI 

You need to [[start your service|Getting-Started-on-Windows-0.1.0#Start-the-service]] to access the UI.

Go on ```http://localhost:1880``` and use ```demo```/```loremipsum``` as login information.

Because you haven't created your project yet, the UI prompts you to do so.

[[img/doc/Node-RED-UI-noproject.png|No project]]

### Create whole new project

Follow the creation process and fill the information below:
* ```GIT username```
* ```GIT email address```
* ```Project name```
* ```Project description``` (optional)
* Leave ```Flow file``` "as is"
* Enable encryption (recommended) : ```yes```
* ```Custom key```

### Clone from existing repository

Go on ```http://localhost:1880``` and use ```demo```/```loremipsum``` as login information.<br/>
The UI prompts you to create your project.

Follow the clone repository process and fill the information below:
* ```GIT username```
* ```GIT email address```
* ```GIT repo url```: the project name will be filled automatically
* ```credentials encryption key```


## Solution B: Using Git manually
This option is only possible for a project versioned with git. You just need to put your source code in the projects folder.
In [[img/doc/folder.png|Folder]]`VBM/projects`, clone your project and run:

```bash
git clone ssh://gitsshurl
```

If your project uses a credential secret key, you then need to specify it in the [[img/doc/file.png|File]]`VBM/.config.json file`. Search for the following lines:

```js
{
   "projects": {
      "projects": {
         "mybot": {
            "credentialSecret": "[your secret here]"
         }
      }
   }
// ... other node-red specific information
 }
```

Please note that the key "mybot" should be the same as your bot folder name.

## Solution C: If migrating from an older version of the VISEO Bot Maker

In your current bot project, edit the [[img/doc/file.png|file]]```data/package.json``` file and add the following lines:
```
{
    ...
    "node-red": {
        "settings": {
            "flowFile": "data/flows.json",
            "credentialsFile": "data/flows_cred_<env>.json"
        }
    }
}
``` 
These lines will ensure that Node-RED will be able to find your flow files and credentials.
Then you can follow the [[Clone from repository|Windows-installation#clone-from-existing-repository]] steps.