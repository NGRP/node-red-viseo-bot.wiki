<img src="https://v1zo.viseo.io/static/ban2.png" alt="VISEO Bot Maker" width="100%">

<br>
<br>

The `node-red-contrib-viseo` project contains a set of Node-RED nodes open-sourced by [VISEO](http://www.viseo.com/) to build smart applications and conversational assistants. As it is only containing `npm` packages, you will not need to clone it. 

The **VISEO Bot Maker** is related to 2 other repositories that you will need to clone during set-up:
- The [`node-red-viseo-bot`](https://github.com/NGRP/node-red-viseo-bot) repo is the framework.
- The [`viseo-bot-template`](https://github.com/NGRP/viseo-bot-template) repo is a template for a project.

***

You will find in this wiki:

- [Getting Started](https://github.com/NGRP/node-red-contrib-viseo/wiki/Getting-started): all the installation guidelines
- [Advanced Usages](https://github.com/NGRP/node-red-contrib-viseo/wiki/Advanced-Usages): advices about managing several projects on servers
- [Building Bots](https://github.com/NGRP/node-red-contrib-viseo/wiki/Building-Bots): how to use nodes on Node-RED UI
- [Cookbook](https://github.com/NGRP/node-red-contrib-viseo/wiki/Cookbook): some notes about bots and best practices
- [FAQ](https://github.com/NGRP/node-red-contrib-viseo/wiki/FAQ): frequently ask questions


***

### Packages

You can find a non-exhaustive list of the available nodes [[here|Packages]] (manual update).






| Name | Version | Last update | Description |
|  :---- | :---- | :---- | :---- |
| [node-red-contrib-viseo-amazon](https://flows.nodered.org/node/node-red-contrib-viseo-amazon) | 0.2.0-alpha.1 | 2019-06-28 | [channel] Amazon Alexa channel node |
| [node-red-contrib-viseo-aws](https://flows.nodered.org/node/node-red-contrib-viseo-aws) | 0.2.0-alpha.1 | 2019-06-28 | AWS Lex and Reckognition nodes |
| [node-red-contrib-viseo-bear](https://flows.nodered.org/node/node-red-contrib-viseo-bear) | ~0.2 | 2019-06-28 | Bear2b image analysis node |
| [node-red-contrib-viseo-blink](https://flows.nodered.org/node/node-red-contrib-viseo-blink) | 0.2.0-alpha.5 | 2019-06-28 | Blink cameras APIS node |
| [node-red-contrib-viseo-bot-message](https://flows.nodered.org/node/node-red-contrib-viseo-bot-message) | 0.6.0-alpha.1 | 2019-06-28 | Sends messages to users (needs VISEO bot servers - connectors). |
| [node-red-contrib-viseo-bot-socketio](https://flows.nodered.org/node/node-red-contrib-viseo-bot-socketio) | ~0.0 | 2019-06-27 | Uses [Socket.io](http://socket.io/) as a channel connector to build your own application. |
| [node-red-contrib-viseo-bot-wrapper](https://flows.nodered.org/node/node-red-contrib-viseo-bot-wrapper) | ~0.0 | 2019-06-28 | [channel] Bot wrapper to test and simulates channels |
| [node-red-contrib-viseo-botbuilder](https://flows.nodered.org/node/node-red-contrib-viseo-botbuilder) | 0.9.0-alpha.1 | 2019-06-28 | A **bot server** node to connect to a [Microsoft Bot Builder](https://github.com/Microsoft/BotBuilder) application. |
| [node-red-contrib-viseo-chatbase](https://flows.nodered.org/node/node-red-contrib-viseo-chatbase) | ~0.1 | 2019-07-01 | A node to send logs to Chatbase. |
| [node-red-contrib-viseo-credentials](https://flows.nodered.org/node/node-red-contrib-viseo-credentials) | ~0.1 | 2019-06-24 | A Node-RED node to store and manipulate credentials in the flow. |
| [node-red-contrib-viseo-dialogflow](https://flows.nodered.org/node/node-red-contrib-viseo-dialogflow) | 0.2.0-alpha.2 | 2019-06-28 | A **bot server** node to connect to [Dialogflow](https://dialogflow.com/) server (Google Assistant, Google Home), and a node to perform NLP (Natural Language Processing). |
| [node-red-contrib-viseo-ethjs](https://flows.nodered.org/node/node-red-contrib-viseo-ethjs) | ~0.1. | 2019-06-28 | EthJS account and transaction nodes |
| [node-red-contrib-viseo-facebook](https://flows.nodered.org/node/node-red-contrib-viseo-facebook) | 0.4.0-alpha.1 | 2019-06-28 | A **bot server** node to connect to a Facebook Messenger chatbot, with different tools like menu, handover, or logs... |
| [node-red-contrib-viseo-ffmpeg](https://flows.nodered.org/node/node-red-contrib-viseo-ffmpeg) | 0.3.0-alpha.3 | 2019-06-28 | FFMPEG media treatment command node |
| [node-red-contrib-viseo-file](https://flows.nodered.org/node/node-red-contrib-viseo-file) | 0.3.0-alpha.4 | 2019-06-24 | A set of Node-RED node working on files to provide features not available in Node-RED Core. |
| [node-red-contrib-viseo-google-actions](https://flows.nodered.org/node/node-red-contrib-viseo-google-actions) | 0.1.0-alpha.5 | 2019-06-28 | Google Actions node |
| [node-red-contrib-viseo-google-maps](https://flows.nodered.org/node/node-red-contrib-viseo-google-maps) | 0.2.0-alpha.1 | 2019-06-28 | Google Maps node |
| [node-red-contrib-viseo-google-speech](https://flows.nodered.org/node/node-red-contrib-viseo-google-speech) | 0.4.0-alpha.1 | 2019-06-28 | Google Speech TTS and STT node |
| [node-red-contrib-viseo-google-spreadsheet](https://flows.nodered.org/node/node-red-contrib-viseo-google-spreadsheet) | 0.4.0-alpha.1 | 2019-06-28 | Get/set data from/to a Google Spreadsheet using the Google Sheets API.  |
| [node-red-contrib-viseo-google-youtube](https://flows.nodered.org/node/node-red-contrib-viseo-google-youtube) | 0.2.0-alpha.1 | 2019-06-28 | Google Youtube Playlist and Search nodes |
| [node-red-contrib-viseo-help](https://flows.nodered.org/node/node-red-contrib-viseo-help) | 0.2.0-alpha.2 | 2019-06-24 | Some nodes to help using Node-RED, such as diff, auth, HTML comments... |
| [node-red-contrib-viseo-iadvize](https://flows.nodered.org/node/node-red-contrib-viseo-iadvize) | 0.1.0-alpha.1 | 2019-06-28 | [channel] iAdvize channel node |
| [node-red-contrib-viseo-inbenta](https://flows.nodered.org/node/node-red-contrib-viseo-inbenta) | 0.1.0-alpha.6 | 2019-06-28 | Inbenta language analysis node |
| [node-red-contrib-viseo-jimp](https://flows.nodered.org/node/node-red-contrib-viseo-jimp) | ~0.2 | 2019-06-28 | Jimp image treatment node |
| [node-red-contrib-viseo-logs](https://flows.nodered.org/node/node-red-contrib-viseo-logs) | ~0.2 | 2019-06-28 | Azure, Xiti, Sqlite... logs nodes |
| [node-red-contrib-viseo-loop](https://flows.nodered.org/node/node-red-contrib-viseo-loop) | 0.4.0-alpha.8 | 2019-06-24 | Performs loops through objects and arrays. |
| [node-red-contrib-viseo-mongodb](https://flows.nodered.org/node/node-red-contrib-viseo-mongodb) | 0.5.0-alpha.2 | 2019-06-28 | Configuration node to connect the NOSQL node to a MongoDB database. |
| [node-red-contrib-viseo-ms-decision](https://flows.nodered.org/node/node-red-contrib-viseo-ms-decision) | ~0.0 | 2019-06-28 | Microsoft Cognitive Services Decision node |
| [node-red-contrib-viseo-ms-graph](https://flows.nodered.org/node/node-red-contrib-viseo-ms-graph) | 0.3.0-alpha.8 | 2019-06-28 | Microsoft Graph authentication and Excel nodes |
| [node-red-contrib-viseo-ms-language](https://flows.nodered.org/node/node-red-contrib-viseo-ms-language) | ~0.0 | 2019-06-28 | Microsoft Cognitive Services Language nodes |
| [node-red-contrib-viseo-ms-search](https://flows.nodered.org/node/node-red-contrib-viseo-ms-search) | ~0.0 | 2019-06-28 | Microsoft Cognitive Services Search nodes |
| [node-red-contrib-viseo-ms-speech](https://flows.nodered.org/node/node-red-contrib-viseo-ms-speech) | ~0.0 | 2019-06-28 | Microsoft Cognitive Services Speech node |
| [node-red-contrib-viseo-ms-vision](https://flows.nodered.org/node/node-red-contrib-viseo-ms-vision) | ~0.0 | 2019-06-28 | Microsoft Cognitive Services Vision nodes |
| [node-red-contrib-viseo-nedb](https://flows.nodered.org/node/node-red-contrib-viseo-nedb) | 0.4.0-alpha.2 | 2019-06-28 | Set/get data in an in memory database named [NeDB](https://github.com/louischatriot/nedb). |
| [node-red-contrib-viseo-nlp-js](https://flows.nodered.org/node/node-red-contrib-viseo-nlp-js) | ~0.0 | 2019-06-28 | NLP.js language analysis node |
| [node-red-contrib-viseo-nosql](https://flows.nodered.org/node/node-red-contrib-viseo-nosql) | 0.5.0-alpha.2 | 2019-06-28 |  |
| [node-red-contrib-viseo-qrcode](https://flows.nodered.org/node/node-red-contrib-viseo-qrcode) | ~0.2 | 2019-06-28 | QRCode image decoder node |
| [node-red-contrib-viseo-random](https://flows.nodered.org/node/node-red-contrib-viseo-random) | ~0.3 | 2019-06-24 | Performs random calls according to outputs. |
| [node-red-contrib-viseo-recast](https://flows.nodered.org/node/node-red-contrib-viseo-recast) | ~0.1 | 2019-06-28 | Recast language analysis node |
| [node-red-contrib-viseo-repeat](https://flows.nodered.org/node/node-red-contrib-viseo-repeat) | 0.3.0-alpha.2 | 2019-06-24 | Uses different repeat calls according to outputs. |
| [node-red-contrib-viseo-salesforce](https://flows.nodered.org/node/node-red-contrib-viseo-salesforce) | 0.2.0-alpha.5 | 2019-06-28 | Salesforce API node |
| [node-red-contrib-viseo-sarah](https://flows.nodered.org/node/node-red-contrib-viseo-sarah) | ~0.2 | 2019-06-28 | [channel] SARAH home automation nodes |
| [node-red-contrib-viseo-sensit](https://flows.nodered.org/node/node-red-contrib-viseo-sensit) | ~0.1 | 2019-06-28 | Sensit sensors API node |
| [node-red-contrib-viseo-soap](https://flows.nodered.org/node/node-red-contrib-viseo-soap) | ~0.0 | 2019-06-28 | SOAP requests helper node |
| [node-red-contrib-viseo-socketio](https://flows.nodered.org/node/node-red-contrib-viseo-socketio) | 0.3.0-alpha.1 | 2019-06-28 | Socket.io in and out nodes |
| [node-red-contrib-viseo-soundex](https://flows.nodered.org/node/node-red-contrib-viseo-soundex) | 0.2.0-alpha.2 | 2019-06-28 | Soundex text analytis nodes |
| [node-red-contrib-viseo-sox](https://flows.nodered.org/node/node-red-contrib-viseo-sox) | 0.1.0-alpha.2 | 2019-06-28 | SoX audio analysis command node |
| [node-red-contrib-viseo-tokenizer](https://flows.nodered.org/node/node-red-contrib-viseo-tokenizer) | ~0.2 | 2019-06-24 | Transforms a set of data into a string token. |
| [node-red-contrib-viseo-trello](https://flows.nodered.org/node/node-red-contrib-viseo-trello) | ~0.3 | 2019-06-28 | Trello list Card and Webhooks nodes |
| [node-red-contrib-viseo-wechat](https://flows.nodered.org/node/node-red-contrib-viseo-wechat) | 0.3.0-alpha.1 | 2019-06-28 | [channel] WeChat channel node |
| [node-red-contrib-viseo-zendesk](https://flows.nodered.org/node/node-red-contrib-viseo-zendesk) | 0.1.0-alpha.1 | 2019-06-28 | [channel] ZenDesk channel nodes |
