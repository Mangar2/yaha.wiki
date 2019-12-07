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

## Functions

<dl>
<dt><a href="#formatReason">formatReason(reason)</a></dt>
<dd><p>Formats a message reason as information string for an alert</p>
</dd>
<dt><a href="#publish">publish(message, config)</a> ÔçÆ <code>Message</code></dt>
<dd></dd>
</dl>

<a name="formatReason"></a>

## formatReason(reason)

Formats a message reason as information string for an alert

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| reason | <code>Reason</code> | reson array to format |

<a name="publish"></a>

## publish(message, config) ÔçÆ <code>Message</code>
**Kind**: global function  
**Returns**: <code>Message</code> - message containing the status. Send it back to the broker  
**Access**: public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| message | <code>Message</code> |  | the data to publish to the messaging app |
| message.topic | <code>string</code> |  | the topic is used to select the sensor id from config |
| message.value | <code>number</code> |  | the value to publish ("alert", "warning", "message") |
| config | <code>object</code> |  | configuration |
| config.host | <code>string</code> |  | name of the pushover host |
| config.path | <code>string</code> |  | path to the interface |
| [config.port] | <code>port</code> | <code>443</code> | portnumer of open sense map (usually 443) |
| config.token | <code>string</code> |  | pushover token for authentication |
| config.user | <code>string</code> |  | pushover user for authentication |
| config.devices | <code>Array.&lt;string&gt;</code> |  | array of device name |


