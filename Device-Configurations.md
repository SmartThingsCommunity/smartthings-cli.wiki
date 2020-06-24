## Overview
Device configurations provide a standard API for defining how a device will be displayed in SmartThings app. A device configuration only contains the user configurable options for the presentation of a device

A `device presentation` is generated based on a device configuration. It is expanded into a more detailed form that provides everything the client will need to render the device in the various views of the UI.

Device configurations exist to allow device integrators to override the default view behavior laid out in the capability presentations for the device's capabilities.

## Views
There are three main views of a device in the SmartThings app.

### Dashboard View
The dashboard view determines how a device will be rendered on the main dashboard of the app.
It shows a single [state](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations#state) and [action](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations#actions) due to the small space in the dashboard view.

### Detail View
This describes what the device will look like once the device card is tapped, and the device is being displayed full screen.

### Automation View
The automation section describes how the process for setting up an automation for a device will look. This includes which UI elements will be used for the "if" (`condition`) part of the automation, as well is the "then" (`action`) part.


## Creating a Device Configuration
Most of the device configuration is optional. However, if you wish your device's capabilities to display in the SmartThings app, it will be necessary to include a reference to them within the corresponding view in the device config. When referencing a capability from a device configuration, if no `values` are supplied, the defaults defined in the capability presentation will be used.

For this reason, all Capabilities included in the device configuration must have capability presentations defined.

See more in [Capability Presentations](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations)

Here we will go through create a device configuration for a custom dimmer switch which supports on/off (switch capability), as well as dimmer settings (switchLevel capability)

For our example, a default implementation of the `switch` capability is used in the `comp1` component of the device, to show that a device may use multiple displays of a capability for different components.

### Dashboard View
Here is an example of a dashboard that could describe our custom thermostat.
The state and action of the Dashboard card may have a mutiple items, because of the limited space, only one is shown.
To show the state and action that appears according to the device status, visibleCondition can be specified. Dashboard card shows the first visibleCondition-satisfied item among the listed items.
It is considered that the visibleCondition is satisfied by default when the visibleCondition is omitted.
```json
"dashboard": {
    "states": [
        {
            "component": "main",
            "capability": "thermostatMode",
            "version": 1,
            "values": [
                {
                    "key": "thermostatMode.value",
                    "enabledValues": [
                        "cooling",
                        "heating",
                        "auto"
                    ]
                }
            ],
            "visibleCondition": {
                "component": "main",
                "capability": "switch",
                "value": "switch.value",
                "operator": "EQUALS",
                "operand": "on"
            }
        },
        {
            "component": "main",
            "capability": "thermostatCoolingSetpoint",
            "version": 1,
            "values": [
                {
                    "key": "coolingSetpoint.value",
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
            "capability": "switch",
            "version": 1
        }
    ]
}
```

### Detail View
Here is another view of the custom thermostat we documented above.  Notice we are using the same override values as before because we want our device to show these capabilities in a consistent manner.

#### Example
Here is another view of the custom dimmer switch from above.
You will notice that we are using the same override values because we wish our device to show these capabilities with a consistent set of overridden values.
For our example, a default implementation of the `switch` capability is used in the `comp1` component of the device, to show that a device may use multiple displays of a capability for different components.

```json
"detailView": [
    {
        "component": "main",
        "capability": "switch",
        "version": 1
    },
    {
        "component": "comp1",
        "capability": "switch"
    },
    {
        "component": "main",
        "capability": "thermostatMode",
        "version": 1,
        "values": [
            {
                "key": "setThermostatMode",
                "enabledValues": [
                    "cooling",
                    "heating",
                    "auto"
                ]
            }
        ]
    },
    {
        "component": "main",
        "capability": "thermostatCoolingSetpoint",
        "version": 1,
        "values": [
            {
                "key": "coolingSetpoint.value",
                "range": [
                    10,
                    80
                ],
                "step": 1
            }
        ]
    }
]
```

### Automation View
The device configuration automation section is similar to the previous two views, just a way to override values set forth in the underlying capability presentation. `conditions` is a new field, but the structure is identical to the `states` and `actions` structure dashboard above.

Note: In our automation actions, we will only display the switch with "on" argument. For thermostatMode, we will exclude "heating" mode for safety.

For a description of how these automation views are constructed for a capability presentation, please see: [Capability Presentations: Automation](https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations#automation)

```json
"automation": {
    "conditions": [
        {
            "component": "main",
            "capability": "switch"
        },
        {
            "component": "comp1",
            "capability": "switch"
        },
        {
            "component": "main",
            "capability": "thermostatMode",
            "version": 1,
            "values": [
                {
                    "key": "setThermostatMode",
                    "enabledValues": [
                        "cooling",
                        "heating",
                        "auto"
                    ]
                }
            ]
        },
        {
            "component": "main",
            "capability": "thermostatCoolingSetpoint",
            "version": 1,
            "values": [
                {
                    "key": "coolingSetpoint.value",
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
            "capability": "switch",
            "values": [
                "key": "setSwitch",
                "enabledValues": [
                    "on"
                ]
            ]
        },
        {
            "component": "comp1",
            "capability": "switch",
            "values": [
                "key": "setSwitch",
                "enabledValues": [
                    "on"
                ]
            ]
        },
        {
            "component": "main",
            "capability": "thermostatMode",
            "version": 1,
            "values": [
                {
                    "key": "setThermostatMode",
                    "enabledValues": [
                        "cooling",
                        "auto"
                    ]
                }
            ]
        },
        {
            "component": "main",
            "capability": "thermostatCoolingSetpoint",
            "version": 1,
            "values": [
                {
                    "key": "setCoolingSetpoint",
                    "range": [
                        10,
                        80
                    ],
                    "step": 1
                }
            ]
        }
    ]
}
```
