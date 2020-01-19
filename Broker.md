# Abstract

The broker is the core element of yaha. It is a central element distributing information between all participants. It starts passive and waits for services to connect.

The broker uses the http protocol and implements the MQTT protocol as far as it is possible based on http. The broker supports two interface version: 0.0 and 1.0, but 0.0 is deprecated and is only supported for backward compatibility. Please use 1.0

This description does not cover by far the full MQTT protocol, please read its specification to better understand this broker if you like to know details.

There is no security in the broker, do not use it in open networks. There are some elements helping implementing security later but currently they are of no use. 

## Connecting

Every client must connect to the broker before usage. To connect it must provide:
* clientId a unique identifier (string) for each client
* host the host name the client is listening on
* port the port number, the client is listening on
* clean a "clean" flag, if true, the client will be forgotten once disconnected
* keepAlive keep Alive tag in milliseconds. If the client did not send a ping or a publish longer than keep alive, it will be automatically disconnected (and forgotten, if the clean flag is set).

example:
```curl
curl --location --request PUT 'yahapi:9001/connect' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{
    "clientId": "demo",
    "host": "host",
    "port": 9002,
    "clean": true,
    "keepAlive": 600000
}'
```
it will respond with statuscode 200 and 
```javascript
{
    "present": 0,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    }
}
```

If you do not include the "clientId" in the request, it will for example reply with statuscode 400 and the message:
```javascript
{
    "error": connect Connect wrong parameters: 
    {
        "clientId":"missing property clientId"
    }
}
```
Or if you provide nothing:
```javascript
{
    "error": "connect Connect wrong parameters", 
    "clientId": "missing property clientId",
    "host": "missing property host",
    "port": "missing property port",
    "clean": "missing property clean"
}
```

## View client status

You can retrieve the client status with "GET clients/[clientId]":
```JSON
{
    "_clientId": "demo",
    "_host": "host",
    "_port": 9002,
    "subscribePattern": {
        "topicPatternList": {}
    },
    "nextMessageId": 0,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    },
    "qos2Queue": {},
    "_orderedTopicsQueue": {
        "_queues": {}
    },
    "_qos0Queue": {
        "_queue": []
    },
    "keepAlive": 600000,
    "lastActiveTimestamp": 1579444862623,
    "startToTransmitTimestamp": 0,
    "version": "1.0",
    "clean": true,
    "status": "connected",
    "connectTimestamp": 1579444862623
}
```
## Subscribe

As you see in the status, the client did not subscribe to anything. It is connected but will not get any messages. To get messages subscribe to the broker (after connecting). You subscribe by providing topics and quality of services:
Please see the MQTT standard for getting infos on the quality of service levels 0, 1, 2.

```curl
curl --location --request PUT 'yahapi:9001/subscribe' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{ 
	"clientId": "demo",
	"subscribe": {
			"outdoor/temperature": 1,
			"$SYS/incident/%": 2
		}
}

reply (telling us that the first subscription is of qos 1 and the second of qos 2 as requested: (status 200)
{
    "qos": [
        1,
        2
    ]
}
```
Now take a look on the client, it shows the subscriptions in the object "topicPatternList"

```JSON
{
    "_clientId": "demo",
    "_host": "host",
    "_port": 9002,
    "subscribePattern": {
        "topicPatternList": {
            "outdoor/temperature": 1,
            "$SYS/incident/%": 2
        }
    },
    "nextMessageId": 0,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    },
    "qos2Queue": {},
    "_orderedTopicsQueue": {
        "_queues": {}
    },
    "_qos0Queue": {
        "_queue": []
    },
    "keepAlive": 600000,
    "lastActiveTimestamp": 1579444862623,
    "startToTransmitTimestamp": 0,
    "version": "1.0",
    "clean": true,
    "status": "connected",
    "connectTimestamp": 1579444862623
}
```
## Publish

Now it is time to publish a message to the broker. Please note that you will receive your own message, if you subscribe to it. As I subscribed from Postman there is no real client listening. Thus if I publish he cannot send the data to the client. Lets take a look

We publish a message with QoS=1 - we need to use the send-token ("senddemo") that is currently just implemented for future use and is now trivial ... It is send to the client as an answer of "connect"

```curl
curl --location --request PUT 'yahapi:9001/publish' \
--header 'Content-Type: application/json' \
--header 'id: 1' \
--header 'qos: 1' \
--header 'version: 1.0' \
--header 'retain: 0' \
--data-raw '{ 
	"token": "senddemo",
	"topic": "outdoor/temperature",
	"value": "2",
	"reason": [
       {
            "message": "demo"
        }
    ]
}
```
It replies with the header field "packet" set to "puback" (publish acknowledged) and a return code of 204, no content.
if we are fast, we can see the message in the clients queue, it is one queue in the ordered topic queues list (queues for qos 1, 2; qos 0 has a separate queue as we fire-and-forget in qos 0:

```javascript
{
    "_clientId": "demo",
    "_host": "host",
    "_port": 9002,
    "subscribePattern": {
        "topicPatternList": {
            "outdoor/temperature": 1,
            "$SYS/incident/%": 2
        }
    },
    "nextMessageId": 1,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    },
    "qos2Queue": {},
    "_orderedTopicsQueue": {
        "_queues": {
            "outdoor/temperature": [
                {
                    "_qos": 1,
                    "_retain": false,
                    "_payload": {
                        "topic": "outdoor/temperature",
                        "value": 2,
                        "reason": [
                            {
                                "message": "demo"
                            },
                            {
                                "message": "received by broker",
                                "timestamp": "2020-01-19T15:07:58.088Z"
                            }
                        ]
                    },
                    "_packetid": 0,
                    "_transmitTimestamp": 1579446478111,
                    "_status": "sending",
                    "_retryCount": 1,
                    "_clientId": "demo",
                    "_host": "host",
                    "_port": 9002,
                    "_version": "1.0",
                    "_token": "receivedemo"
                }
            ]
        }
    },
    "_qos0Queue": {
        "_queue": []
    },
    "keepAlive": 600000,
    "lastActiveTimestamp": 1579446478089,
    "startToTransmitTimestamp": 0,
    "version": "1.0",
    "clean": true,
    "status": "connected",
    "connectTimestamp": 1579446388192
}
```

Waiting a little we get a complete different view. The broker tried 10 times to send the message and then automatically disconnects the client (as it did not respond). As the client connected with "clean: true", all messages and subscriptions are cleaned up. You can see the client status is "clean" now ...

```javascript
{
    "_clientId": "demo",
    "_host": "host",
    "_port": 9002,
    "subscribePattern": {
        "topicPatternList": {}
    },
    "nextMessageId": 1,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    },
    "qos2Queue": {},
    "_orderedTopicsQueue": {
        "_queues": {}
    },
    "_qos0Queue": {
        "_queue": []
    },
    "keepAlive": 600000,
    "lastActiveTimestamp": 1579446478089,
    "startToTransmitTimestamp": 0,
    "version": "1.0",
    "clean": true,
    "status": "clean",
    "connectTimestamp": 1579446388192
}
```

Starting from the begin with a "clean: false" connection, subscribing, publishing and waiting, we get a different view. The status is now disconnected, it keeps the message and the subscriptions. If you connect again - everything is still there an the broker will start to transmit the message again.
```javascript
{
    "_clientId": "demo",
    "_host": "host",
    "_port": 9002,
    "subscribePattern": {
        "topicPatternList": {
            "outdoor/temperature": 1,
            "$SYS/incident/%": 2
        }
    },
    "nextMessageId": 2,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    },
    "qos2Queue": {},
    "_orderedTopicsQueue": {
        "_queues": {
            "outdoor/temperature": [
                {
                    "_qos": 1,
                    "_retain": false,
                    "_payload": {
                        "topic": "outdoor/temperature",
                        "value": 2,
                        "reason": [
                            {
                                "message": "demo"
                            },
                            {
                                "message": "received by broker",
                                "timestamp": "2020-01-19T15:14:10.417Z"
                            }
                        ]
                    },
                    "_packetid": 1,
                    "_transmitTimestamp": 1579446940673,
                    "_status": "duplicate",
                    "_retryCount": 10,
                    "_clientId": "demo",
                    "_host": "host",
                    "_port": 9002,
                    "_version": "1.0",
                    "_token": "receivedemo"
                }
            ]
        }
    },
    "_qos0Queue": {
        "_queue": []
    },
    "keepAlive": 600000,
    "lastActiveTimestamp": 1579446850417,
    "startToTransmitTimestamp": 0,
    "version": "1.0",
    "clean": false,
    "status": "disconnected",
    "connectTimestamp": 1579446843953
}
```

## Disconnect

Disconnecting is quite obvious. It will set the status to Disconnect or Clean and for clean delete all messages and subscriptions (dependent on the clean setting while connecting).

```javascript
curl --location --request PUT 'yahapi:9001/disconnect' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{
    "clientId": "demo"
}
```

## Logging

The broker supports logging that can be set by the interface "Log". The Log interface has 3 "modules", ["send", "receive", "all"] where "all" is send and receive. If you set the log, it will replace the last log setting - there is no way to add or delete log entries from the list.

This is a typical log setting for the broker. It will log all send and received $SYS topics ($SYS are system messages usually produced by the broker itself) and the outdoor temperature

```curl
curl --location --request PUT 'yahapi:9001/log' \
--header 'Content-Type: application/json' \
--data-raw '[
	{
		"module": "received",
		"topic": "$SYS/#"
	},
	{
		"module": "send",
		"topic": "$SYS/#"
	},
	{
		"module": "all",
		"topic": "outdoor/temperature/+"
	}
]
```

Publishing the temperature message now produces the following log output when reconnecting (remember, I am disconnected, but have a non clean session with a temperature message. Thus it will now try to send this message again and will still not find a host):
2020-1-19 16:27:08 host:9002 send outdoor/temperature==2 [getaddrinfo ENOTFOUND host]

You have a full control which messages and situations will be logged. The broker produces $SYS messages for many events (like connect/disconnect/subscribe/unsubscribe...) that you can control to log in details too.