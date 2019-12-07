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

## Functions

<dl>
<dt><a href="#getSubscriptions">getSubscriptions(config)</a>  <code>Array.&lt;string&gt;</code></dt>
<dd><p>Gets the subscriptions for the service</p>
</dd>
<dt><a href="#publish">publish(message, config)</a>  <code>Message</code></dt>
<dd><p>Publishes a value to opensensemap (you need an account to do this)</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Sensor">Sensor</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Sensors">Sensors</a> : <code><a href="#Sensor">Array.&lt;Sensor&gt;</a></code></dt>
<dd><p>array of sensors</p>
</dd>
</dl>

<a name="getSubscriptions"></a>

## getSubscriptions(config)  <code>Array.&lt;string&gt;</code>
Gets the subscriptions for the service

**Kind**: global function  
**Returns**: <code>Array.&lt;string&gt;</code> - array of subscriptions  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | configuration (sensors, ...) |
| config.sensors | [<code>Sensors</code>](#Sensors) | opensensemap sensor configuration |
| config.qos | <code>number</code> | quality of service for message transport |

<a name="publish"></a>

## publish(message, config)  <code>Message</code>
Publishes a value to opensensemap (you need an account to do this)

**Kind**: global function  
**Returns**: <code>Message</code> - message containing the status. Send it back to the broker  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| message | <code>Message</code> |  | the data to publish on the opensensemap |
| message.topic | <code>string</code> |  | the topic is used to select the sensor id from config |
| message.value | <code>number</code> |  | the value to publish to the sensor |
| config | <code>object</code> |  | configuration (sensors, ...) |
| config.id | <code>string</code> |  | sensebox id (provided by open sens map) |
| config.host | <code>string</code> |  | host of open sense map |
| [config.port] | <code>port</code> | <code>443</code> | portnumer of open sense map (usually 443) |
| config.sensors | [<code>Sensors</code>](#Sensors) |  | opensensemap sensor configuration |

<a name="Sensor"></a>

## Sensor : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the sensor |
| unit | <code>string</code> | unit of the sensor |
| topic | <code>string</code> | topic the sensor is matched to |
| id | <code>string</code> | opensensmap unique id |

<a name="Sensors"></a>

## Sensors : [<code>Array.&lt;Sensor&gt;</code>](#Sensor)
array of sensors

**Kind**: global typedef  
