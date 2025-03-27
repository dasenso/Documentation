---
id: g8hcimzq2knlij6o4mt0c94
title: Message Queueing Service
desc: ''
updated: 1742037747593
created: 1720719633467
---
The _Message Queuing_ service is assumed by _RabbitMQ_ through its native implementation of the _AmQP_ protocol. The **PUB** service sends messages to _Queue_ via _Exchange_ that will route the message according to _message headers_ set according to the project name, api level etc. Should the _Exchange_ fail to route the _message_ then a fallback will capture it for later (manual) processing through _Alternate Exchange_ setup routing to the "Collector" queue.\
For enhanced reliability, all _Queues_ are _Lazy_ ( "`x-queue-type`" : "`classic`", "`x-queue-version`" : "`2`","`x-queue-mode`": "`lazy`").\
The _Exchange_ uses the _Headers Exchange Type_ with the _Routing Key_ composed of both ("`x-match`":"`all`") attributes: "Project" (string) and "api" (string). Each _Queue_ name is build by concatenating the project's name + underscore '\_' + api level as defined by **PUB** (e.g.: Respiration_1.1).