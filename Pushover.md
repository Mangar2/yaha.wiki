# Pushover integration

Pushover is an App supporting alarm push messages. As I do not have my own app, I use this app to receive push messages.
The interface is quite simple and can be found in @mangar2/pushover

You need an account and register your devices for the push messages to use pushover. This process is not described here - go to the pushover app provider

## Integration with the broker

Use the "externalservice" client to connect the pushover service to the broker. All you need to do is to provide the right configuration

## Configuration

Your main configuration file of your home automation system needs to provide the following configuration to support.
pushover:
{
        "pushover": {
            "host": "api.pushover.net",
            "path": "/1/messages.json",
            "token": your token,
            "user": your user,
            "devices": ["device1", "device2", ...],
            "subscriptions": { "$SYS/incident": 2 }
        }
}

All configuration options but "subscriptions" are needed, if you like to use the pushover service alone. The subscription connects the service with the broker. In this example all messages that are published with the topic "$SYS/Incident" are sent to the pushover app - with quality of service 2.

