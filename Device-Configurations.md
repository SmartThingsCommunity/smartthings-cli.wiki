# Device Presentation

## Overview
Device configurations provide a standard API for defining how a device will be displayed in SmartThings app. A device configuration only contains the user configurable options for the presentation of a device

A device presentation is generated based on a device configuration. It is expanded into a more detailed form that provides everything the client will need to render the device in the various views of the UI. 

Device configurations exist to allow device integrators to override the default view behavior laid out in the capability presentations for the device's capabilities.

## Views
There are three main views of a device in the SmartThings app.

### Dashboard View
The dashboard view determines how a device will be rendered on the main dashboard of the app. 

### Detail View
This describes what the device will look like once the device card is tapped, and the device is being displayed full screen.

### Automation View
The automation section describes how the process for setting up an automation for a device will look. This includes which UI elements will be used for the "if" (`condition`) part of the automation, as well is the "then" (`action`) part.

### Terms

#### States  
Within the context of device configurations, states are used for overriding the formatted state strings as defined in the [capability presentation states](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations#state).  This allows devices to have state strings that are relevant to their particular device integration.

#### Actions
Simialar to Device Configuration states, actions here are meant as overrides to the underlying capability presentation values that the device is referencing. See: 

#### Conditions  
Conditions define states that will trigger automations to fire. These can be defined within capability presentations, but overriden here if a device wishes to deviate from that definition in some way.

For more description of the underlying abstractions see: [Capability Presentations](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations#conditions)


## Creating a Device Configuration
Most of the device configuration is optional. However, if you wish your device's capabilities to display in the SmartThings app, it will be necessary to include a reference to them within the corresponding view in the device config. When referencing a capability from a device configuration, if no `values` are supplied, the defaults defined in the capability presentation will be used.

For this reason, all Capabilities included in the device configuration must have capability presentations defined. 

See more in [Capability Presentations](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations)

Here we will go through create a device configuration for a custom dimmer switch which supports on/off (switch capability), as well as dimmer settings (switchLevel capability)

For our example, a default implementation of the `switch` capability is used in the `comp1` component of the device, to show that a device may use multiple displays of a capability for different components.

### Dashboard View
Here is an example of a dashboard that could describe our custom dimmer switch.

```json
"dashboard": {
    "states": [
        {
            "component": "main",
            "capability": "switch",
            "values": [
                {
                    "key": "switch",
                    "enabledValues": [
                        "on"
                    ]
                }
            ]
        },
        {
            "component": "main",
            "capability": "switchLevel",
            "values": [
                {
                    "key": "level",
                    "range": [
                        10,
                        80
                    ],
                    "step": 1
                }
            ]
        }, 
        {
            "component": "comp1",
            "capability": "switch"
        }
            
    ],
    "actions": [
        {
            "component": "main",
            "capability": "switchLevel",
            "values": [
                {
                    "key": "level",
                    "range": [
                        10,
                        80
                    ],
                    "step": 1
                }
            ]
        },
        {
            "component": "main",
            "capability": "switch",
            "values": [
                {
                    "key": "switch",
                    "enabledValues": [
                        "on"
                    ]
                }
            ]
        },
        {
            "component": "comp1",
            "capability": "switch"
        }
    ]
}
```

### Detail View
Here is another view of the custom dimmer switch we documented above.  Notice we are using the same override values as before because we want our device to show these capabilities in a consistent manner.

#### Example
Here is another view of the custom dimmer switch from above.
You will notice that we are using the same override values because we wish our device to show these capabilities with a consistent set of overridden values.

In our example, we are choosing not to give the user the ability to automate against the `switch` capability from `comp1`, so we exclude it from the following JSON.

```json
"detailView": [
    {
        "component": "main",
        "capability": "switch",
        "values": [
            {
                "key": "switch",
                "enabledValues": [
                    "on"
                ]
            }
        ]
    },
    {
        "component": "main",
        "capability": "switchLevel",
        "values": [
            {
                "key": "level",
                "range": [
                    10,
                    80
                ],
                "step": 1
            }
        ]
    }, 
    {
        "component": "comp1",
        "capability": "switch"
    }
]
```

### Automation View
The device configuration automation section is similar to the previous two views, just a way to override values set forth in the underlying capability presentation. `conditions` is a new field, but the structure is identical to the `states` and `actions` structure detailed above.

Note: In our automation section we have included both the "on" and "off" values in our enabled values for the Switch.switch attribute. As these are the only 2 values specified in the capability, we need not include this at all, but to illustrate the usage of the field we have.

In our automation conditions, we will only display the switch if the value is "off", due to the `visible condition` that we have defined. This is to say, that when setting up an automation condition, we can limit whether or not this capability shows up in the `conditions` or `actions` section of the automation based on the state described in the `visible condition`

For a description of how these automation views are constructed for a capability presentation, please see: [Capability Presentations: Automation](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations#automation)

```json
"automation": {
    "conditions": [
        {
            "component": "main",
            "capability": "switch",
            "values": [
                {
                    "key": "switch",
                    "enabledValues": [
                        "on", 
                        "off"
                    ]
                }
            ]
        },
        {
            "component": "main",
            "capability": "switchLevel",
            "values": [
                {
                    "key": "level",
                    "range": [
                        10,
                        80
                    ],
                    "step": 1
                }
            ]
        }
            
    ],
    "actions": [
        {
            "component": "main",
            "capability": "switchLevel",
            "values": [
                {
                    "key": "level",
                    "range": [
                        10,
                        80
                    ],
                    "step": 1
                }
            ]
        },
        {
            "component": "main",
            "capability": "switch",
            "values": [
                {
                    "key": "switch",
                    "enabledValues": [
                        "on", 
                        "off"
                    ]
                }
            ],
            "visibleCondition": {
                "capability": "switch",
                "component": "main",
                "attribute": "switch",
                "operator": "EQUALS",
                "operand": "off"
            }
        }
    ]
}
```
