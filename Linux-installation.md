***
* [[Requirements| Linux-installation#Requirements]]
* [[Install the VISEO Bot Maker| Linux-installation#Install-the VISEO-Bot-Maker]]
***



# Requirements

* **[Node.js]** We recommend using [nvm](https://github.com/creationix/nvm) to get a proper Node.js installation, so that node is tied to your user privileges thus preventing any security issues resulting from the use of the root user (or sudo):
```bash
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
nvm install 8
```

* **[PM2]** We also strongly recommend you install [PM2](https://github.com/Unitech/pm2) to manage your Node.js processes. It will restart your processes if they crash.

```bash
npm install -g pm2
```

<br>

# Install the VISEO Bot Maker

<img src="https://raw.githubusercontent.com/wiki/NGRP/node-red-viseo-bot/img/doc/installation-linux-0.png" alt="Folder view" align="right"/>

The VISEO Bot Maker relies on a [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

At the end of the installation, you should have your folders organized according to the opposite tree structure.

<br/><br/>

```bash

# install the framework

mkdir ~/bots && cd ~/bots
git clone https://github.com/NGRP/node-red-viseo-bot.git framework
cd framework
git checkout v0.1.0
npm install
```

The **framework** folder will contain : 

* [[img/doc/folder.png|Folder]] `conf` : configuration files for Node-RED and the framework
* [[img/doc/folder.png|Folder]] `node_modules` : all the installed nodes (`node-red-viseo-contrib` and packages)
* [[img/doc/file.png|File]] `start.sh` or `start.bat` is used to launch any bot when configured
* [[img/doc/file.png|File]] `package.json` contains all the targeted nodes
* ...

