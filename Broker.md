# Abstract

The broker is the core element of yaha. It is a central element distributing information between all participants. It starts passive and waits for services to connect.

The broker uses the http protocol and implements the MQTT protocol as far as it is possible based on http. The broker supports two interface version: 0.0 and 1.0, but 0.0 is deprecated and is only supported for backward compatibility. Please use 1.0

This description does not cover by far the full MQTT protocol, please read its specification to better understand this broker if you like to know details. I recommend to use the "@mangar2/mqttclient" to communicate with the broker. It implements everything needed and you do not have to understand the broker in detail.

The broker implements no security, do not use it in open networks. There are some elements helping implementing security later but currently they are of no use. 

## Connect

Connect to the broker first. To connect provide:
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
The broker responds with statuscode 200 and the payload:
```javascript
{
    "present": 0,
    "token": {
        "send": "senddemo",
        "receive": "receivedemo"
    }
}
```

* present is 1, if there is an active session for this client.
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
```Curl
curl --location --request GET 'yahapi:9001/clients/demo' \
--header 'history: true' \
--header 'version: 1.'
```

The broker responds with the full internal state of the "demo" client. It supports getting all clients by "GET clients" too.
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

Clients must subscribe to receive messages. Only connected clients can subscribe to messages. Subscribe by providing topics and "quality of services" (QoS):
(Please see the MQTT standard for getting infos on the "quality of service" levels.)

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

The broker replies by a list of quality of services matching the subscribe request or with "QoS": [128], if subscribing is not possible. The status code is 200 on success and 400 on error.
{
    "qos": [
        1,
        2
    ]
}
```

The client stores the subscriptions in the object "topicPatternList":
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

Connected clients can publish messages to the broker. Please note that clients can receive its own messages, if they subscribe to it. The following example is a call from Postman without providing a client. Thus the broker will try to send messages to the client, but without success. 

The following curl sends a message with QoS=1 to the client. The send-token must be provided ("senddemo"). The token implementation is added for future use, it does not provide any security currently. 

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
The broker replies with the header field "packet": "puback" (publish acknowledged) and a return code of 204.
The client session queue holds the message and the broker will try to send this message to the connected client. If there is no client, the broker will try to send it 10 times for QoS= 1 or QoS=2. If you provide QoS=0 ("fire and forget") then the broker will just send it once and ignore any send error. 
The broker has separate queues for each topic the topic specific queues are stored in the property "orderedTopicLists":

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
The broker tries 10 (configurable) times to send the message and then automatically disconnects the client if it does not respond. If the client connected with "clean": true, all messages and subscriptions are cleaned up. The broker internally sets the client status to "clean":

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

If the client connects with "clean": false (after connect, subscribe, publish and waiting for 10 non successful sends), the status is disconnected and the client session keeps the message and the subscriptions. The broker starts to transmit the message again after a new call to connect:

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

A PUT disconnect set the status to "disconnect" or "clean". If it is set to clean all messages and subscriptions are deleted. 

```javascript
curl --location --request PUT 'yahapi:9001/disconnect' \
--header 'Content-Type: application/json' \
--header 'version: 1.0' \
--data-raw '{
    "clientId": "demo"
}
```

## Logging

The broker supports logging. Logging is configured by the configuration file or by sending a "PUT log" request. The Log interface supports 2 log "modules", ["send", "receive"]. If you specify "all" as module the rule is applied to send and receive. Setting the log replaces the current log setting. It is not possible to add or delete parts of it.

The following example sets the log to send and received $SYS topics ($SYS are system messages usually produced by the broker itself) and the outdoor temperature.
The wildcard '#' matches all following text and '+' matches a section of the topic. For Example 'a/+/b' matches 'a/hello/b' and a/# matches 'a/anything/else'.
Note: '#' matches to anything but messages beginning with $SYS. 
Note: '/#' does not match to topics not beginning with '/' like 'hello/world' but to '/hello/world'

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

Will messages are send when a client auto-disconnects. It is not send, when the client calls "PUT disconnect". The broker stores not more than one will message per client. Will messages are set in connect requests by providing a "will" property with the following sub-properties:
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

To publish a retain message set the retain flag in the header to '1'. The broker stores not more than one retain message by topic. The retain message is not client dependent, any other client can overwrite the retain message:

```curl
curl --location --request PUT 'yahapi:9001/publish' \
--header 'Content-Type: application/json' \
--header 'id: 1' \
--header 'qos: 1' \
--header 'version: 1.0' \
--header 'retain: 1' \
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
Sending a retain message with empty value (not provided or null) deletes the current retain message for the provided topic.

A retain message is sent automatically, when a client subscribes to the corresponding topic. The following log shows a client with the id "retain/demo" and the host "retainhost":

```log
2020-1-20 22:52:27 (qos1) received $SYS/broker/connect=success [request from retain/demo]
2020-1-20 22:52:27 192.168.0.94:9005 (qos1) send $SYS/broker/connect==success [request from retain/demo]
2020-1-20 22:52:31 (qos1) received $SYS/broker/subscribe=[1] [request from retain/demo]
2020-1-20 22:52:31 192.168.0.94:9005 (qos1) send $SYS/broker/subscribe==[1] [request from retain/demo]
2020-1-20 22:52:31 retainhost:9002 send outdoor/temperature==2 [getaddrinfo ENOTFOUND retainhost]
```