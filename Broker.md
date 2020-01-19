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
it will respond with statuscode 200 and the payload 'conack' (connect acknowledge)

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
