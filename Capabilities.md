# Custom Capabilities
Custom capabilities are defined by the developer.  A custom capability consists of a namespace and a capability name to uniquely identify it.

## Namespace
A namespace is an identifier used to group a developer's capabilities together. A namespace is created for the developer when the first capability is created for the accoount. The namespace is generated based on the developer's account information and there is one namespace per account. The generated namespaces are unique and presented in a way that is easy to remember. A namespace might look something like `perfectlife6617`. 

## Capability
A capability is created under the developer's namespace. When accessing the capablility, it is referenced in the format `namespace.capabilityName`. This combination is referred to as the `capabilityId`. An example could be `perfectlife6617.colorTemperature`. Capabilities consist of attributes and commands. 

### Attributes
Attributes are used to describe the state of a capability and stores its status. In the following example, a light can be a range of color temperatures ranging from warm to cool. The `schema` that defines the color temperature attribute is [JSON schema version 4](http://json-schema.org/specification-links.html#draft-4).

```json
"attributes": {
    "colorTemperature": {
        "schema": {
            "type": "object",
            "properties": {
                "value": {
                    "type": "integer",
                    "minimum": 1,
                    "maximum": 30000
                },
                "unit": {
                    "type": "string",
                    "enum": [
                        "K"
                    ],
                    "default": "K"
                }
            },
            "additionalProperties": false
        },
        "required": [
            "value"
        ]
    }
}
```

### Commands
Commands describe the functionality of a capability and what a device can do. In the color temperature example, the light can be set to a value representing how warm or cool it is. 

```json
"commands": {
    "setColorTemperature": {
        "arguments": [
            {
                "name": "temperature",
                "optional": false,
                "schema": {
                    "type": "integer",
                    "minimum": 1,
                    "maximum": 30000
                }
            }
        ]
    }
}
```

## Creating a Custom Capability
When creating a custom capability, consider what statuses the capability can have (attributes) and what it can do (commands). When the first custom capability is created for an account, a unique namespace will be generated. In the following example, a capability for color temperature is created. 

```json
{
  "name": "Color Temperature",
  "attributes": {
    "colorTemperature": {
      "schema": {
        "type": "object",
        "properties": {
          "value": {
            "type": "integer",
            "minimum": 1,
            "maximum": 30000
          },
          "unit": {
            "type": "string",
            "enum": [
              "K"
            ],
            "default": "K"
          }
        },
        "additionalProperties": false
      },
      "required": [
        "value"
      ]
    }
  },
  "commands": {
    "setColorTemperature": {
      "arguments": [
        {
          "name": "temperature",
          "optional": false,
          "schema": {
            "type": "integer",
            "minimum": 1,
            "maximum": 30000
          }
        }
      ]
    }
  }
}
```

On successful creation, a message will be returned with the full capabilityId `<namespace>.colorTemperature`. Note that the version has defaulted to `1` and the `status` to `proposed`.

```json
{
    "id": "<namespace>.colorTemperature",
    "version": 1,
    "status": "proposed",
    "name": "Color Temperature",
    "attributes": {
        "colorTemperature": {...}
    },
    "commands": {
        "setColorTemperature": {...}
    }
}
```

## Using a custom capability
Custom capabilities are assigned to devices via device profiles. Anyone who knows the capabilityId and version has access to view details about the capability. However, there are no special permissions needed to use a custom capability on a device profile. Only the namespace owner is able to create capabilities under that namespace. 