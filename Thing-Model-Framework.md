# Overview

While the Thing Model (TM) is only an (optional) extension of the [WoT Thing Description specification](https://www.w3.org/TR/wot-thing-description11/), it takes a central role in the Smart Sensor Actuator Architecture. 
Every IoT device implementing the Smart Sensor Actuator framework (a.k.a SSA Thing) must be associated with a valid SSA Application Thing Model (AppTM). This Thing Model dictates what features the Thing implements and provides the template used to instantiate valid Thing Descriptions during the _registration_ and _mutation_ phases **(TODO: insert wiki link)**.

[[https://github.com/dvalnn/SmartSensorActuator/blob/main/uml/tm_relations.png|alt=Thing Model framework class diagram]]

Represented in the class diagram above, an SSA Thing is an instantiation of its AppTM, which details the Things's application-specific affordances and is composed of two submodels: a Platform TM (PlatTM) and an SSA Embedded Core TM (EmbCTM).

1. The PlatTM models the characteristics of the computational platform running the SSA Thing and its peripherals. For instance, an IoT temperature sensor may be implemented using a Raspberry Pi Pico coupled with an analog temperature sensor, so its PlatTM should be made to reflect that.

2. The EmbCTM models the specific instance of the SSA Embedded Core (SSAEmbC) instance running on the IoT device. The EmbCTM dictates the core interaction affordances implemented by the SSA Thing, independent of the specific application. (**TODO: insert wiki link**)

3. The AppTM models the application code running on the SSAEmbC instance and its interaction affordances. Mutations of the AppTM can be requested according to the SSA Thing Model Mutation Protocol (**TODO: insert wiki link**) to trigger application code updates and configuration changes in SSA Things.

## Modeling conventions and recommendations

1. Application Thing Model:
  - the AppTM **must** include at least two entries in the "links" section for the PlatTM and the EmbCTM.
  - the AppTM **must** conform to the same protocol bindings utilized by the EmbCTM, if applicable.
  - the PlatTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"platform"`.
  - the EmbCTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"SSAEmbC"`.

2. SSA Embedded Core Thing Model:
  - TODO

3. Platform Thing Model:
  - TODO

### Examples

For instance, the AppTM for an SSA Temperature Sensor could be composed as such:

``` json
{
    "@context": [
        "https://www.w3.org/2022/wot/td/v1.1",
        "https://raw.githubusercontent.com/w3c/wot-binding-templates/refs/heads/main/bindings/protocols/mqtt/context.jsonld"
    ],
    "@type": "tm:ThingModel",
    "title": "tempSensor",
    "version": {
        "model": "0.1.0"
    },
    "links": [
        {
            "rel": "tm:submodel",
            "href": "https://raw.githubusercontent.com/dvalnn/SmartSensorActuator/refs/heads/main/thing_models/runtimes/ssa_umqtt_core.tm.json",
            "type": "application/tm+json",
            "instanceName": "SSAEmbC"
        },
        {
            "rel": "tm:submodel",
            "href": "https://github.com/dvalnn/SmartSensorActuator/blob/main/thing_models/platforms/rpi_pico_w.tm.json",
            "type": "application/tm+json",
            "instanceName": "platform"
        }
    ],
    "properties": {
        "temperature": {
            "type": "number",
            "unit": "degree Celsius",
            "readOnly": true,
            "writeOnly": false,
            "observable": true,
            "description": "Temperature of the sensor",
            "forms": [
                {
                    "href": "mqtt://{{MQTT_BROKER_ADDR}}",
                    "mqv:filter": "ssa/{{THING_UUID_V4}}/properties/tempSensor/temperature",
                    "mqv:retain": true,
                    "mqv:qos": 1,
                    "op": [
                        "readproperty",
                        "observeproperty",
                        "unobserveproperty"
                    ],
                    "contentType": "application/json"
                }
            ]
        }
    }
}
```

The base Thing models, in this case, are the SSA uMQTT Embedded Core (instance name SSAEmbC) and the Raspberry Pi Pico W Thing Model (instance name platform)
The uMQTT Embedded Core is an implementation of the [Micropython Embedded Core](https://github.com/dvalnn/SmartSensorActuator/blob/main/thing_models/ssa_core.tm.json) 
using MQTT as the communication protocol and JSON as the serialization format.

Regarding application-specific affordances, this TM lists only the "temperature" property, which WoT clients may read or observe. For more context, see the 
[WoT MQTT Protocol Binding Template](https://w3c.github.io/wot-binding-templates/bindings/protocols/mqtt/index.html)
