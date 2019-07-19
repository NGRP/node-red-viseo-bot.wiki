***
* [[Installation| Linux-installation#Installation]]
* [[Creating a project| Linux-installation#Creating-a-project]]
* [[Configuration| Linux-installation#Configuration]]
* [[Starting the service| Linux-installation#Starting-the-service]]
***

Your projects are located in your ```~/bots/projects``` folder.<br/>
[[img/doc/installation-linux-1.png|view projects]]

- Solution A: [[from the UI|Linux-installation#Solution-A-From-the-UI]]
- Solution B: [[using git manually|Linux-installation#Solution-B-using-git-manually]]
- Solution C: [[migrating from an older version of the VISEO Bot Maker|Linux-installation#Solution-C-migrating-from-an-older-version-of-the-VISEO-Bot-Maker]]


## Solution A: From the UI 

You need to [[start your service|Linux-installation#Start-the-service]] to access the UI.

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
The UI prompts you to create your project

Follow the clone repository process and fill the information below:
* ```GIT username```
* ```GIT email address```
* ```GIT repo url```: the project name will be filled automatically
* ```credentials encryption key```

## Solution B: Using Git manually
This option is only possible for a project versioned with git.

You just need to put your source code in the [[img/doc/folder.png|Folder]]projects folder.

So go to this folder and clone your project
```bash
cd ~/bots/projects
git clone ssh://gitsshurl
```

If your project uses a credential secret key, you then need to specify it in the [[img/doc/file.png|File]]~/bots/.config.json file. Search for the following lines:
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

Then you can follow the [[clone from repository|Linux-installation#Clone-from-existing-repository]] steps


***

# Configuration

In our framework, the file `framework/conf/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.

We have modified it so that it would accept environmental variables and also so that it would load additional conf information in each project's [[img/doc/file.png|File]]`conf/config.js` file.

## The project configuration

Each project has a [[img/doc/file.png|File]]`conf/config.js` file which contains environment-related configuration information. 

### Content
#### Authorized Users
Among other things, this file defines the credentials that will grant you access to the bot editing interface.
The `admin.users` array contains for each user object:
```js
{
    username: "demo", 
    password: "password hash", 
    permissions: "*"
}
```
#### Server configuration
The `server` object contains the following fields: 
```js
{
    host: "https://yourHostUrl", 
    verbose: false,
    key: "VISEObotMakerKey"
}
```

### Hash your passwords

You **MUST** update [the password](http://nodered.org/docs/security) defined in [[img/doc/file.png|File]]`conf/config.js`.

First create a new password with the command lines:
```
cd ~/bots/framework
npm install bcryptjs
node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 8));" your-password-here
```
Copy the resulting hash.
Then edit your `config.js` file:
```
cd ~/bots/projects/mybot/conf/
vim config.js
```
Search for the following lines, change the username and paste the password:
```

"admin": {
    users: [{
        username: "demo",
        password: "new password hash", 
        permissions: "*"
    }]
}
```
### Get a VISEO Bot Maker Key

Using the framework requires a valid key, which you can get for free [here](https://key.bot.viseo.io/). The aim for us is to be able to know which versions of the framework are installed, and which packages are most used in order to better prioritize our maintenance efforts.

The usage of this key is not mandatory, you can run the service without having it but we would appreciate that you use it to help us improve our project.

The key is actually used by our most relevant nodes only (servers/connectors, messages, NLP, computer vision, etc.).
Data is collected when the `input` event is triggered. Each day, the following object is sent to our servers:

```javascript
{
   "info": {
       "start": /* timestamp: first collected data */,
       "end":   /* timestamp: last collected data */,
       "key":   /* VISEO Bot KEY */
   },
   "data": [{
       "type":  /* node type */,
       "start": /* timestamp: first collected data for this node type */,
       "end":   /* timestamp: last collected data for this node type */,
       "nodes": /* number of nodes for this type */,
       "calls": /* number of calls */
   }, ...]
}
```
### Define each of your environments

In the empty provided project, the configuration is set for the `config.dev`environment. You will need to define similar configurations for each environment you will need.

In the same file, you can also change the `server.host` value to match your bot url, and the `server.verbose` boolean to log messages in the console (default is `true`, but you may want to disable it in production).

```
config.dev = {
    "admin": { ... },
    "server": { 
        "host": "https://your.dev.bot/url/",
        "verbose": true,
        "key": "devKey"
    }
};
config.prod = {
    "admin": { ... },
    "server": { 
        "host": "https://your.prod/bot/url/",
        "verbose": false,
        "key": "prodKey"
    }
};
```
