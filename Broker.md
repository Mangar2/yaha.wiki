# Abstract

The broker is the core element of yaha. It is a central element distributing information between all participants. It starts passive and waits for services to connect.

The broker uses the http protocol and implements the MQTT protocol as far as it is possible based on http. The broker supports two interface version: 0.0 and 1.0, but 0.0 is deprecated and is only supported for backward compatibility. Please use 1.0

This description does not cover by far the full MQTT protocol, please read its specification to better understand this broker if you like to know details.

There is no security in the broker, do not use it in open networks. There are some elements helping implementing security later but currently they are of no use. 

## Connect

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

* present is 1, if there was already an active session for this client.
* token is used to publish ("send") or receive ("receive") data - client view. The client must provide the "send" token to publish data to the broker

If "clientId" is not included in the request, the broker will for example reply with statuscode 400 and the message:
```javascript
{
    "error": connect Connect wrong parameters: 
    {
        "clientId":"missing property clientId"
    }
}
```
Or nothing is provided:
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

Retrieve the client status with "GET clients/[clientId]":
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

The client is connected but will not get any messages. To get messages subscribe to the broker. Subscribe by providing topics and quality of services:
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
The client shows the subscriptions in the object "topicPatternList" now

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
    ...
}
```
## Publish

Connected clients can publish a messages to the broker. Please note that clients can receive its own messages, if they subscribe to it. This example is started from Postman without providing a client listening to the port. Thus the broker cannot send messages to the registered client. 

The following curl sends a message with QoS=1 to the client. The send-token must be provided ("senddemo"). The implementation is made for future use, it does not provide any security currently. 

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
The broker replies with the header field "packet": "puback" (publish acknowledged) and a return code of 204, no content.
The client queue now has a message for a moment, it is one queue in the ordered topic queues list (queues for qos 1, 2; qos 0 has a separate queue):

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
    ...
}
```
The broker tries 10 (configurable) times to send the message and then automatically disconnects the client if it does not respond. As the client is currently connected with "clean": true, all messages and subscriptions are cleaned up and the client status is "clean" now:

```javascript
{
    "_clientId": "demo",
    ...
    "version": "1.0",
    "clean": true,
    "status": "clean",
    "connectTimestamp": 1579446388192
}
```

After starting from the begin with a "clean": false connection, subscribing, publishing and waiting, the status is disconnected and the session is still available keeping the message and the subscriptions. (Note: The broker starts to transmit the message after a new call to connect)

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

Disconnect set the status to "disconnect" or "clean". If it is set to clean all messages and subscriptions are deleted. 

```javascript
curl --location --request PUT 'yahapi:9001/disconnect' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{
    "clientId": "demo"
}
```

## Logging

The broker logs are configured by the configuration file or by sending a "POST log" request. The Log interface supports 2 log "modules", ["send", "receive" or "all"] where "all" configures send and receive. Setting the log replaces all former log settings. It is not possible to add or delete parts of the log settings 

The following example sets the log to send and received $SYS topics ($SYS are system messages usually produced by the broker itself) and the outdoor temperature.
The wildcard '#' matches all following text and '+' matches a section of the topic. For Example 'a/+/b' matches 'a/hello/b' and a/# matches 'a/anything/else'.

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

Publishing the temperature message produces the following log output when reconnecting (if being disconnected and having a non clean session with a temperature message):
2020-1-19 16:27:08 host:9002 send outdoor/temperature==2 [getaddrinfo ENOTFOUND host]

The broker publishes $SYS messages for many events (like connect/disconnect/subscribe/unsubscribe...). A client can subscribe to those message and the log can be configured to print this messages. Connect, subscribe, publish produces:

```log
0|broker  | 2020-1-19 22:05:45 (qos1) received $SYS/broker/connect=success [request from demo]
0|broker  | 2020-1-19 22:05:48 (qos1) received $SYS/broker/subscribe=[1,2] [request from demo]
0|broker  | 2020-1-19 22:05:54 host:9002 send outdoor/temperature==2 [getaddrinfo ENOTFOUND host]
0|broker  | 2020-1-19 22:06:04 host:9002 send outdoor/temperature==2 [getaddrinfo ENOTFOUND host]
...
0|broker  | 2020-1-19 22:07:24 host:9002 send outdoor/temperature==2 [getaddrinfo ENOTFOUND host]
```
10 sends until auto-disconnect

## Auto disconnect

The broker auto disconnects, if
* It sends many 10 (configurable) requests without reply 
* It does not receive any messages from the client

### pingreq

Send pingreq to keep connected:

```curl
curl --location --request PUT 'yahapi:9001/pingreq' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{ 
	"token": "senddemo"
}
```
response: statuscode 204, with header-field "packet": "pingresp" 

### keepAlive

Set a short keepAlive time to disconnect fast (for example for a battery device going asleep after sending). The following curl connects with an auto disconnect after 10 seconds:

```curl
curl --location --request PUT 'yahapi:9001/connect' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{
    "clientId": "demo",
    "host": "host",
    "port": 9002,
    "clean": true,
    "keepAlive": 10000
}'
```
### Will message

Will messages are send when a client auto-disconnects. The broker stores maximum one will message per client. Will messages are set with a connect request with the following properties:
* qos: will message quality of service 0,1 or 2
* retain: true, if the will message is a retain message (see retain messages)
* topic: the topic of the will message
* value: the value of the will message

Example:

```curl
curl --location --request PUT 'yahapi:9001/connect' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{
    "clientId": "demo",
    "host": "host",
    "port": 9002,
    "clean": true,
    "keepAlive": 10000,
    "will": {
    	"qos": 1,
    	"retain": false,
    	"topic": "$SYS/disconnect/demo",
    	"value": "error"
    }
}
```
The following log shows messages send to a client subscribed to all messages. The first line shows the successful connection and the second line the will message due to auto disconnect.
```log
0|broker   | 2020-1-19 23:05:27 192.168.0.94:9005 (qos1) send $SYS/broker/connect==success [request from demo]
0|broker   | 2020-1-19 23:05:42 192.168.0.94:9005 (qos1) send $SYS/disconnect/demo==error [client demo was auto disconnected]
```
## Retain message

Publishing a message with a retain flag set to true, the message is stored as retain message and is additionally published like all messages. Sending a retain message with empty value (not provided or null) deletes the retain message.

The retain message is sent promptly, if any client subscribes to the matching topic. 