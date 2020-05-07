## Overview
A capability presentation defines how a capability is rendered in the SmartThings app. 

This guide describes the different areas of the app's UI and how they are expressed in the JSON schema. 
Learn more about the APIs under the [`capabilities`](https://smartthings.developer.samsung.com/docs/api-ref/st-api.html) section.

## Creating a Capability Presentation
Capability presentations are created by using an existing capability ID and version. The presentation describes how the capability will look in the app, what actions and states are shown, as well as how conditions and actions are expressed in an automation.

## Dashboard
The dashboard is the main view in the SmartThings app that shows a list of devices and their statuses.

### State  
You can use the State attribute to show the current status of the capability on a device. This can be a formatted string with an attribute value. For example the following: `{{<attributeName>.value}}{{<attributeName>.unit}}` could be used to describe a temperature result of 73F.

#### State Alternatives
"Alternatives" in the state model mean that we can replace an attribute value with a specific string when the value is equal to a test value. In the example below, instead of listing the `play` and `pause` values, the alternative provides something that makes more sense with the label in the state.

### Actions
Dashboard actions have a display type and allow the user to initiate an action on a device from the dashboard.  Allowed display types are the following: `"pushButton"`, `"ToggleSwitch"`, `"Switch"`, `"StandbyPowerSwitch"`, `"PlayPause"`, and `"PlayStop"`. Display types are explained in more detail at: TODO - insert link to the display types in displayTypes.md

### Dashboard Example
Here is an example of a dashboard that could describe a music player. 

```json
"dashboard": {
    "states": [
        {
            "label": "Player is {{<attributeName>.value}}",
            "alternatives": [
                {
                    "key": "play",
                    "value": "playing"
                },
                {
                    "key": "pause",
                    "value": "paused"
                }
            ]
        }
    ],
    "actions": [
        {
            "playPause": {
                "command": {
                    "name": "Play",
                    "play": "play",
                    "pause": "pause"
                },
                "state": {
                    "attribute": "Play",
                    "play": "play",
                    "pause": "pause"
                }
            }
        }
    ]
}
```

## Detail View
The detail view is displayed when the user clicks on a device. The detail view requires a `label` and a `displayType`. Available display types for detail view include `"toggleSwitch" "standbyPowerSwitch" "switch" "slider" "pushButton" "playPause" "playStop" "list" "textField" "numberField" "stepper" ` and `"status"`. More details on available options for display types can be found in the [SmartThings API](https://smartthings.developer.samsung.com/docs/api-ref/st-api.html).

Here is an abbreviated example of a music player that allows the user to start, pause, and control volume from the detail view.
```json
"detailView": [
    {
        "label": "Pause",
        "displayType": "playPause",
        "playPause": {...}
    },
    {
        "label": "Stop",
        "displayType": "playStop",
        "playStop": {...}
    },
    {
        "label": "Volume",
        "displayType": "slider",
        "slider": {...}
    }
]
```

## Automation
The automation section describes how the process for setting up an automation for a device will look. 

### Conditions
An automation condition is the `if` portion of an automation. This section determines how the user is able to choose a value for the automation to be triggered by.
The condition under which an automation for this capability is triggered can be rendered with the following display types: `"Slider" "List" "NumberField" "TextField"`. 

### Actions
An automation action is the `then` portion of an automation. This section determines how the user is able to configure the effect of the automation once the `condition` is triggered.
The action that an automation will take when triggered can be rendered with the following display types: `"Slider" "List" "NumberField" "TextField"`

### Automation Example
The following is an example for the music player that allows automations based on volume condition and play status. Here you can set up an automation based on volume while the actions allow the device to be turned on or off in an automation.
```json
"automation": {
    "conditions": [
        {
            "label": "Volume",
            "displayType": "Slider",
            "Slider": {
            "range": [
                0,
                11
            ],
            "step": 1,
            "attribute": "volume"
            }
        }
    ],
    "actions": [
        {
            "label": "Player actions",
            "displayType": "List",
            "List": {
                "alternatives": [
                {
                    "key": "on",
                    "value": "on",
                    "type": "active",
                    "description": "Play music"
                },
                {
                    "key": "off",
                    "value": "off",
                    "type": "active",
                    "description": "Stop music"
                }
                ]
            }
        }
    ]
}
```
## Language Support
Language support can be indicated with an array of strings. This indicates to the app which languages are available. 
