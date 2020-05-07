# Display Types
Display types are used in capability presentations. They identify different visual representations that can be used to display a capability in the SmartThings app. Each view(dashboard, detail view, and automations) has a different set of display types available. This guide describes each of the display types by view. 

The payload examples shown are valid; however, they are abbreviated to show the most common use-cases. Additional fields, such as alternative texts and groupings, can be found in the complete API documention found [HERE](https://smartthings.developer.samsung.com/docs/api-ref/st-api.html).

## Dashboard

### pushButton
The `pushButton` display type will render a capability as a button on the dashboard. A command for the capability is required on a `pushButton`. It may also be defined with a label and unit to describe the button's state. 

```json
"pushButton": {
    "command": "activate",
    "state": {
        "label": "Activate",
        "unit": "",
    }
}
```

### Switches
There are multiple display options for switches. The display types available are `switch`, `toggleSwitch`, and `standbyPowerSwitch`. All switches follow a similar structure, but render differently in the app. A `switch` will be rendered with an on/off icon while a `standbyPowerSwitch` will have an on/standby icon. A `toggleSwitch` will show a sliding toggle. Below is an example for a switch that will display in the app as a toggle. 

```json
"toggleSwitch": {
    "command": {
        "name": "EZSwitch",
        "on": "on",
        "off": "off"
    },
    "state": {
        "attribute": "EZSwitch",
        "on": "on",
        "off": "off",
        "label": "My Switch",
    }
}
```

### Play Status
The options for rendering play status are `playStop` and `playPause`. Both have a similar payload structure for describing the state of a player. It is similar to a `switch` type, but will display as a play, pause, or stop symbol in the dashboard. 

```json
"playPause": {
    "command": {
        "name": "play",
        "play": "play",
        "pause": "pause"
}   ,
    "state": {
        "attribute": "play",
        "play": "play",
        "pause": "pause",
        "label": "Music player",
    }
}
```

## Detail View
Display types in the detail view will be rendered when a user clicks on the device card from the main dashboard. There are several additional display types available for the detailed views. 

### pushButton
See [Dashboard pushButton](#pushButton).

### Switches
See [Dashboard Switches](#switches).

### Play Status
See [Dashboard Play Status](#Play-Status).

### Slider
A `slider` can be used to select a range of integer values. It can be useful for describing a temperature or volume.

```json
"slider": {
    "range": [
        0,
        100
    ],
    "step": 1,
    "unit": "F",
    "command": "cool",
    "attribute": "temperature"
}
```

### List
A list can be used to display and select a number of options available for a capability. The list elements are described in the `alternatives` section of the payload. The following is an abbreviated example of a list display type for a thermostat.

```json
"list": {
    "command": {
    "name": "thermostatMode",
    "alternatives": [
        {
            "key": "heat",
            "value": "heat"
        },
        {
            "key": "cool",
            "value": "cool"
        },
        {
            "key": "fan",
            "value": "fan"
        }
    ],
    "supportedValues": "supportedThermostatModes"
    },
    "state": {
        "label": "Thermostat Mode",
        "unit": "F",
        "alternatives": [
            {
                "key": "heat",
                "value": "heat"
            },
            {
                "key": "cool",
                "value": "cool"
            },
            {
                "key": "fan",
                "value": "fan"
            }
        ]
    }
}
```

### textField
A `textField` is used for text input and display. The view will have an `Edit` button for the user to input text which will popup an input screen with a field for text, Cancel, and OK buttons.

```json
"textField": {
    "command": "lightColor",
    "state": "lightColor"
}   
```

### numberField
If an integer value is used for input, consider using the `numberField` instead of `textField`. A min and max value can be specified. 
```json
"numberField": {
    "command": "setTemperature",
    "state": {
        "label": "{{temperature.value}}",
        "unit": "{{temperature.unit}}"
    },
    "range": [0, 100]
}
```

### stepper
A `stepper` display type is useful for incremental input changes.  Instead of having the user input a temperature, the user can increase/decrease the value with a +/- icon.

```json
"stepper": {
    "state": {
        "label": "{{temperature.value}}",
        "unit": "{{temperature.unit}}"
	},
    "command": "setTemperature",
    "step": 1,
    "range": [0, 100]
}
```

### status
A capability with a `status` display type does not have an option to control the device with a command.  This is information only communicated to the user of the SmartThings app about the capability's state.

```json
"status": {
    "state": {
        "label": "{{fineDustLevel.value}}",
        "unit": "{{fineDustLevel.unit}}"
    }
}
```

## Automation
Automations have a more limited set of display types available as compared to the other views.

### slider
See [Detail View Slider](#slider).

### list
See [Detail View List](#list).

### numberField
See [Detail View Number Field](#numberField).

### textField
See [Detail View Text Field](#textField).