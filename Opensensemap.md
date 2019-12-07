# Opensensemap

opensensemap.org is a public page showing sensor values. You may - if you like - provide sensor information or get sensor information. This module provides functionality to publish sensor information

You need your own account on opensensemap to publish data. 

## Integration with the broker

Use the "externalservice" client to connect the opensensemap service to the broker. All you need to do is to provide the right configuration

## Configuration

Your main configuration file of your home automation system needs to provide the following configuration to support.

"opensensemap": {
    "station" : "your station name",
    "id" : "your station id",
    "username" : "your user name",
    "password" : "your password",
    "host": "ingress.opensensemap.org",
    "port": 443,
    "qos": 0,
    "sensors": [{
            "name": "temperature",
            "uint": "°C",
            "topic" : "sensor/temperature",
            "id": "your sensor id"
        },
        ...
    ]
}
