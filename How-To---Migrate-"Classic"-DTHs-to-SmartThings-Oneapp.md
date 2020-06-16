# DTH Migration For Custom Capabilities 

## Overview
As SmartThings continues transitioning into a new RESTful model, we are providing tooling for developers to migrate device integrations to to the SmartThings app. This will allow developers to upgrade from custom commands and attributes to the new custom capabilities model.

In order to follow along with the example set forth in this guide, you will want to have the CLI set up, so make sure that you take this step first.

You can download the CLI here from the [releases tab](https://github.com/SmartThingsCommunity/smartthings-cli/releases) and read more about it in the [README](https://github.com/SmartThingsCommunity/smartthings-cli/blob/master/packages/cli/README.md).

It is also recommended that you familiarize yourself with the concepts:
* [[Custom Capabilities|Capabilities#custom-capabilities]]
* [[Capability Presentations]]
* [[Device Configurations]]

## Walkthrough
We are going to walk through a simple example of updating our Device Type Handler (DTH) so that devices installed with the DTH will be easily controlled and displayed in the SmartThings app. The flow will go as follows:

* Convert custom commands and attributes in our DTH to custom capabilities.
* Create custom capabilities through the SmartThings CLI
* Create a capability presentation through the SmartThings CLI for each new capability.
* Update your DTH to use your new custom capabilities
* Generate and create a Device Configuration based on the structure of your DTH
* Publish your DTH with updated keys to link your devices with the new presentations.

***Note*** The last step of publishing your DTH will automatically update the devices installed with this DTH. This step can however be repeated if you decide you would like to change the presentation of your device.

***Note*** Although you can configure the automations section in these entities, the mobile client cannot yet display these. This support is being built into the mobile client, and should be available later this year. If you do configure your automations view now however, once support becomes available, it will just show up for you automatically once the mobile client work is complete.

### Designing your Custom Capabilities
When looking at your DTH, you should design your custom capabilities around encapsulating functionality and related data into logical units. In many cases, this will flow from the way your DTH makes use of custom commands and attributes.

#### Example: Gentle Wake Up Controller
Taking a look at the example DTH file [gentle-wake-up-controller.groovy](https://github.com/SmartThingsCommunity/SmartThingsPublic/blob/master/devicetypes/smartthings/gentle-wake-up-controller.src/gentle-wake-up-controller.groovy), we can see that this has one custom command and one custom attribute. In this case, our custom command is a simple setter, which is fortunate, because the CLI can generate setter commands for you.

For our case, we will create a single custom capability called "Completion Percent".

This capability will have one `number` type attribute called percentComplete with a minimum of 0 and a max of 100, and a setter command, which is offered by the CLI during attribute creation.

### Creating Custom Capabilities
Using the CLI, we can [create](https://github.com/SmartThingsCommunity/smartthings-cli/blob/master/packages/cli/README.md#smartthings-capabilitiescreate) our new capabilities.

`$ smartthings capabilities:create`

Now the CLI will ask you a series of questions about your new capability. 
When choosing a capability name, as we stated above, we have chosen "Completion Percent". When this is specified as the name, the ID will become `<your namespace>.completionPercent`. Your namespace will be automatically generated based on your user credential, so do not worry about needing to specify a namespace.

Here is what the CLI interaction looks like creating the custom capability.

### Creating Capabilities Presentations

Once we have our capability created, we will move onto creating the capability presentation.

Here is the payload for the capability presentation we are going to build for our new capability:
```yaml
dashboard:
  states:
  - label: percent complete {{percentComplete.value}}
detailView:
- label: Completion Status
  displayType: status
  status:
    state:
      label: "{{percentComplete.value}}"
      alternatives:
      - key: '0'
        value: Not Started
      - key: '100'
        value: Complete
- label: Completion Percent
  displayType: slider
  slider:
    range:
    - 0
    - 100
    step: 0.5
    command: setPercentComplete
    attribute: percentComplete
automation:
  conditions:
  - label: Completion Percent
    displayType: slider
    slider:
      range:
      - 0
      - 100
      step: 0.5
      attribute: percentComplete
  actions:
  - label: Completion Percent
    displayType: slider
    slider:
      range:
      - 0
      - 100
      step: 0.5
      command: setPercentComplete
id: connectvirtual42931.completionPercent
version: 1
```
The payload here is relatively complex, so I'm not going to go over every individual field. For that documentation:
*TODO LINK public API docs*
*TODO LINK developer docs*

We will however go over a few of the design decisions that were made.

#### Example Capability Presentation: Dashboard View
In the dashboard view, we are simply going to place a formatted string that gives the status of the capability. We are not going to offer control for this particular capability from the dashboard, because the slider widget does not fit nicely on the dashboard card, and I don't want to design another input type for the percent complete attribute, because that may be confusing for users.

#### Example Capability Presentation: Detail View
In our detail view, we have 2 widgets. One will display the status of the capability, and one will be a slider control for the capability. Note that the slider has a min of 0 and a max of 100 to be consistent with the semantic "percent" nature of the percentComplete attribute.

#### Example Capability Presentation: Automation View
In our automation section, we are going to present a `slider` display type for both `conditions` and `actions`. The main difference between conditions and actions here is that our condition does not include the `command` field. Think of a condition as a state that will trigger the `action`, which corresponds to a `command` on the platform. 

Once we have completed the creation of our capability presentation YAML file, we will use the CLI to post this presentation to the appropriate API.

*TODO: Link to API doc Once public*

### Updating DTH to use Custom Capabilities
Now that we have created our capability presentation, we are ready to make the first modification to our DTH. Log in to the graph IDE.

* Log into graph IDE in the appropriate shard where your DTH is stored. This would be the same place that you set up your original integration. (*example: https://graph-na04-useast2.api.smartthings.com/*) [^1]

* Browse to `My Device Handlers` on the top navigation bar.

* Edit the appropriate device type handler's code.

* Remove custom commands and attributes which were encapsulated in your custom capability. Update direct references to your custom attributes and instead reference them through `{capabilityId}.{attributeName}`. 

* Save and publish your DTH

***Note*** Make sure to grab the Id of your DTH, as it will be necessary for the next step. While you are viewing your DTH, the UUID in the URL bar will be your DTH Id. This will be necessary for the next step.

See the code samples included with this tutorial to see the before and after DTHs for an example.

[^1]: For more information on using graph SmartThings Classic documentation, see: https://docs.smartthings.com/en/latest/

### Generate / Post Device Configuration
Now that you have updated your DTH code with your custom capabilities, we want to create the configuration that will define how the entire device is displayed.

We have provided an endpoint that can generate a basic device configuration for you that will ensure that all of your capabilities show up in each of 3 main views (dashboard, automation, detail view). Most of the device configuration's purpose other than an ability to show or hide capabilities from particular views is to override display defaults from the capability presentations it composes.

The CLI will make this call for generation of the device config, and here is what the API returned:

*TODO: LINK API*

```yaml
mnmn: SmartThings
vid: 5e1d0bb6-be97-34a8-952b-e3fe18dac4cc
type: dth
dpInfo: 
iconUrl: 
dashboard:
  states:
  - component: main
    capability: switch
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: timedSession
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: connectvirtual42931.completionPercent
    version: 1
    values: []
    visibleCondition: 
  actions:
  - component: main
    capability: switch
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: timedSession
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: connectvirtual42931.completionPercent
    version: 1
    values: []
    visibleCondition: 
detailView:
- component: main
  capability: switch
  version: 1
  values: []
  visibleCondition: 
- component: main
  capability: timedSession
  version: 1
  values: []
  visibleCondition: 
- component: main
  capability: connectvirtual42931.completionPercent
  version: 1
  values: []
  visibleCondition: 
automation:
  conditions:
  - component: main
    capability: switch
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: timedSession
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: connectvirtual42931.completionPercent
    version: 1
    values: []
    visibleCondition: 
  actions:
  - component: main
    capability: switch
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: timedSession
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: connectvirtual42931.completionPercent
    version: 1
    values: []
    visibleCondition: 

```
If for instance you did not want to display the state that we configured for the dashboard view for our new capability, `connectvirtual42931.completionPercent`, we could omit its entry from the dashboard section of the device config.

Since the dashboard view has limited space, it is wise to choose a single capability to control with an `action` from this view. In this case, we might remove the other capabilities from our `dashboard actions`, leaving:

```yaml
dashboard:
  states:
  - component: main
    capability: switch
    version: 1
    values: []
    visibleCondition: 
  - component: main
    capability: connectvirtual42931.completionPercent
    version: 1
    values: []
    visibleCondition: 
  actions:
  - component: main
    capability: connectvirtual42931.completionPercent
    version: 1
    values: []
    visibleCondition: 
```
 
Once you are happy with your device configuration, you may use the CLI to post the YAML file to the API.

***Note*** make sure that you keep the `MNMN` and the `VID` fields from your device config handy, because we will need to update your DTH to use these fields 

"mnmn": "SmartThings",
"vid": "5e1d0bb6-be97-34a8-952b-e3fe18dac4cc"

*TODO: LINK API*

### Publish DTH with updated display keys

Now you simply need to take the MNMN and VID from the returned device configuration and add them to your DTH and publish.

To update the vid and mnmn:
* Go back to graph IDE and edit your DTH again
* In the `definition` near the top of the DTH file, either modify existing fields called `vid` and `mnmn`, or add them.

*Example*
```groovy
definition (name: "Gentle Wake Up Controller", namespace: "smartthings", author: "SmartThings", vid: "af1a244e-1816-493f-83f1-246d6491cecf", mnmn: "SmartThingsCommunity") {
```

***Note*** that the VID is a hashed value based on the contents of your device type and device configuration, so as you modify your device config, the value of this key may change. This is the key that the mobile app will use to find your device configuration. 

Once your DTH is published with the final MNMN and VID from the returned device config, the devices using this DTH should already have been updated with the new keys, and the device presentation should be available for the phone to use.

***Note*** The `device presentation` is the entity that the phone uses to display your device. The `device configuration` is a slimmed down input that the presentation service uses to construct the final presentation, which is a full description for how the devices of this type are to be displayed, including all of the capability presentation information and any values you've overridden in your device configuration. 

