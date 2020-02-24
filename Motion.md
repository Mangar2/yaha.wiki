# Motion service

Detecting states is one of the keys to success for a good home automation. This module supports detecting states based on movements.
Use this service, if you have enough motion sensors or other state detection elements installed in your home. A cheap solution would be to combine an ESP8266 with a low cost motion sensor.

Too complicated for you? Yes! it is not easy to get a full automated home - it requires experimenting and some effort. If "home remote control" is enough for you, this is not needed. But if you like to have all automated, rollers, light, power savings, ... then state detection is the key for success.

Ordinary automation will move the rollers at 6:00 in weekdays and at 10:00 at weekend - then in your holidays the will move up at 6:00. Here the system will only move them, if you are awake and it is at least 6:00 and after sunrise, ... and whatever you want.

The only thing you need to do is to find automation use-cases.

## Rules

The motion detection comes with a powerful rule system to set up your own rules. The major packages are "rules" and "decision". They implement the features to evaluate json expressions and decide upon variable values. 

### Example detect sleeping

```JSON
"sleeping": {
    "time": "21:00",
    "duration": "8:00",
    "check": ["=", "system/state/presence", "awake"],
    "durationWithoutMovementInMinutes": 15,
    "require": [
        "first/hallway/main/motion sensor/motion state"
    ],
    "allow": [
        "first/room0/main/motion sensor/motion state",
        "first/room1/main/motion sensor/motion state",
        "first/room2/main/motion sensor/motion state"            
    ],
    "topic": "system/state/presence/set",
    "value": "sleeping"
}
```

The logic of the rule above is 
* If it is later than 21:00
* And the current state is "awake" (the check rule)
* And we did not detect any movement for 15 minutes 
* And we saw a movement on the movement sensor with the name "first/hallway/main/motion sensor/motion state" as last movements (in a 5 seconds timespan) - this is in this example a motion sensor in the floor adjacent to the bedroom
* And we did not see any other motion than in room0, room1, room2 of the first floor as last movements (indicated by the "allow" rules)
THEN
The rule will trigger a "system/state/presence/set" to "sleeping" message

### topic
The topic property of a rule are used to send messages to the broker and can be used to trigger any action.
The topic is either a string:

"topic": "system/state/presence" 
or an Array
"topic": ["system/state/presence", "system/alert"]

The system will send a message to the broker for each provided topic, once the rule is active

### value
The value property contains the value of the message 
A typical message format is 
`{ "topic" : "system/state/presence", "value": "sleeping", "reason": [...] }`
The reason will be filled automatically and will describe the reason why the message was created.

The value section also supports a evaluation feature; Example
`"value": ["switch", "system/state/presence", { "awake": "on", "default": "off" }]`
This will send an "on" value, if the state is awake and an "off" value in all other cases (default).

### require
The require property contains an array of required topics. The rule will only trigger, if all those topics are seen in the last five seconds before movement stopped. 
If you have for example a front door movement sensor, it must be triggered latest, if you leave the house.

### allow
The allow property contains an array of other movement sensors that are allowed in the last five seconds before movement stopped. In the example of the sleeping rule above we will allow movement sensors close to the bed room, but not movement sensor in the cellar. 
If the allow property is provided, all other movements are denied
DO NOT add deny and allow properties in one rule.

### deny
The deny property contains an array of movement sensor that are denied. For example a "wakeup" rule will not be triggered if there is still movement in the bathroom - peoples in the bathroom may go to bed again. 
If the deny property is provided, all other movements are allowed.
DO NOT add deny and allow properties in one rule.

### time
The time property contains a starting time for the rule. A sleeping rule my add a property:
`"time": 22:00`
This will tell the rule to not trigger before 10pm

### duration
The duration property is only relevant together with the the time property. It is the duration of the time. If the rule starts at 22:00 and has a duration of "6:00" (6 hours, 0 minutes), it will not trigger after 4:00.

### noMoveTimeInMinutes
This property sets the amount of minutes without any move before triggering a rule. Set it to some minutes for "absent" or "sleeping" and keep it to 0 for "awake" or "alarm"

### check
The check propery adds additional checks. It is a full decision tree in a JSON format. It is further explained in the automation wiki page. You usually need only simple checks here.
`check": ["=", "system/state/presence", "awake"]`
Compares (the prefix - "=") the variable "system/state/presence" with the value "awake". The check supports also
* `["and" expression ...]`
* `["or" expression ...]`
* `["+" a b]`
* `["-" a b]`
* The compare operators `=, !=, <, <=, >, >= (like [">" 3 5])`
* A switch operator `["switch", "system/state/presence", { "awake": "8:00", "sleeping": "10:00", "absent": "7:00", "default": "7:00"}]` for example to select a time dependent on the presence state

The evaluation tree can also be used in the value or time section.

### Example detecting awake
```JSON
"wakeup": {
    "check": ["=", "system/state/presence", "sleeping"],
    "durationWithoutMovementInMinutes": 0,
    "deny": [
        "first/hallway/main/motion sensor/detection state",
        "first/bathroom/main/motion sensor/detection state"
    ],
    "topic": ["$SYS/presence/set", "system/state/presence"],
    "value": "awake"
},
"homecoming": {
    "check": ["=", "system/state/presence", "absent"],
    "durationWithoutMovementInMinutes": 0,
    "require": [
        "ground/hallway/main/motion sensor/detection state"
    ],
    "allow": [
        "ground/wardrobe/main/motion sensor/detection state"
    ],
    "topic": "system/state/presence",
    "value": "awake"
}          
```

Here are two rules to set awake - one coming from sleeping, any movement will awake, as long as there is no movement in the upper floor or in the bathroom. The rule "homecoming" will trigger on a move in the ground floor. Any other movement should activate an alarm.
