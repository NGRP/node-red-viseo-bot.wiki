***
* [[Requirements| Linux-installation#Requirements]]
* [[Install the VISEO Bot Maker| Linux-installation#Install-the VISEO-Bot-Maker]]
***

## Requirements

* **[Node.js]** We recommend using [nvm](https://github.com/creationix/nvm) to get a proper Node.js installation, so that node is tied to your user privileges thus preventing any security issues resulting from the use of the root user (or sudo):
```bash
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
nvm install 8
```

* **[PM2]** We also strongly recommend you install [PM2](https://github.com/Unitech/pm2) to manage your Node.js processes. It will restart your processes if they crash.

```bash
npm install -g pm2
```

## Install the VISEO Bot Maker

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

***

# Creating a project

[Here](https://github.com/NGRP/node-red-viseo-bot/wiki/Managing-projects#Creating-a-project).

# Start the service

In your root folder, launch the process:
```bash
cd ~/bots
./framework/start.sh --bot mybot --env dev MyBotApp
```

You will get the output:

[[img/doc/pm2-list.png|| process list]]

The complete command line is:
```bash
bash start.sh [ -p port ] [ --url http://url ] [ --docker ] --bot [ botfoldername ] --env [ dev|quali|prod ] [ --log-path pathtologs ] [ --credential-secret passphrase ] [ --no-credential-split ] [--node-red-route aRoute ] app
```
The expected arguments are:
* port: the local port on which the service will run, default ```1880```
* url: the server url to access your service, default in [[bot/conf/config.js|Linux-installation#Server configuration]]
* docker: if the process is running inside a docker container, default ```false```
* bot: the name of your bot folder
* env: your environment, will be used to select your credentials file
* log path: location of pm2 logs
* node red route: the route on which the UI will be available, default ```/```
* credential secret: your secret for credential encryption (used when the Node-RED projects feature is disabled)
* no credential split : prevent the separation of credential files according to NODE_ENV