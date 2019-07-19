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

The VISEO Bot Maker relies on a [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo)  already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

<img src="https://raw.githubusercontent.com/wiki/NGRP/node-red-viseo-bot/img/doc/installation-linux-0.png" alt="Folder view" align="right" width="30%"/>

1. Start creating a folder for the Framework named `bots`
2. Add a `bin` folder inside.
3. Unzip and rename the programs you've downloaded (`nodejs`, `git` and `wget`) in the `bin` folder.
4. Create a `projects` folder in `bots`.
5. Download the [core project](https://github.com/NGRP/node-red-viseo-bot). Unzip it in `bots`, and rename it `framework`.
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

