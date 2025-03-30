# Overview

While the Thing Model (TM) is only an (optional) extension of the [WoT Thing Description specification](https://www.w3.org/TR/wot-thing-description11/), it takes a central role in the Smart Sensor Actuator Architecture. 
Every IoT device implementing the Smart Sensor Actuator framework (a.k.a SSA Thing) must be associated with a valid SSA Application Thing Model (AppTM). This Thing Model dictates what features the Thing implements and provides the template used to instantiate valid Thing Descriptions during the _registration_ and _mutation_ phases **(TODO: insert wiki link)**.

[[https://github.com/dvalnn/SmartSensorActuator/blob/main/uml/tm_relations.png|alt=Thing Model framework class diagram]]

The class diagram above reflects the relationships between the different types of Thing Models in the SSA framework.
The relationships between the different types of Thing Models enforce a modular and extensible architecture while capturing as much information as possible about the devices in the network that can then be used for analytics, code generation, and other purposes in the future.

These relations also serve as a top-level architecture for the expected interactions between the different components of the SSA framework and as a guide for the development of the Thing Models themselves.

Generally, Thing Models developed for an SSA Network should be as self-contained as possible, linking to other Thing Models via the "extension" and "import" mechanisms provided by the WoT TD specification.
This helps to keep the Thing Models modular and reusable across different implementations and to enforce a single source of truth for the application logic and interaction affordances.

Thing Models should also strive for completeness and detail, limiting possible ambiguity when instantiating Thing Descriptions by replacing fields that require instance-specific metadata with placeholders.

Finally, Thing Models should try to decouple affordance definitions from the communication protocol bindings used to interact with the Thing whenever possible.
This helps the development, maintenance, and reusability of Thing Models while creating more possibilities for semantic filtering and grouping of devices in the network.

# Application Thing Model

An AppTM used to instantiate a Thing Description (TD) for an SSA Thing is composed of two submodels: a Platform TM (PlatTM) and an SSA Embedded Core TM (EmbCTM).

The AppTM may also extend from other Thing Models to inherit common properties or affordances. 
Additionally, an AppTM can be modeled as a protocol-specific adaptation of a more generic Application TM, designated as "SSA Application Base" in the diagram.
For instance, an MQTT-specific AppTM can extend a generic AppTM with metadata related to the [MQTT binding protocol template](link here). Things Descriptions that instantiate this composed AppTM will inherit all affordances from the generic AppTM, with the additional metadata required to interact with the Thing via MQTT added on top.

An AppTM models the functionality of an application meant to run on an SSAEmbC instance and its interaction affordances.
An instanced Thing, can be reconfigured by requesting a change of the AppTM that it points to.
The SSA Network will then (try to) update the Thing's application code and configuration to match the new AppTM and re-register the Thing with the updated TD.
This process is known as the SSA Thing Mutation Protocol (**TODO: insert wiki link**).

## AppTM Modeling Rules

- AppTMs **must** include at least two entries in the "links" section for the PlatTM and the EmbCTM.
- AppTMs **must** conform to the same protocol bindings utilized by the EmbCTM, if applicable.
- The PlatTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"ssa:platform"`.
- The EmbCTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"ssa:runtime"`.
- AppTMs **must** include a "title" field to describe the Thing Model.
- AppTMs **must** include a "version" field to track changes to the model.
- AppTMs' "title" field **should** be unique across the network When converted to lower-kebab-case.
- AppTMs **must not** include any "id" field, as this is reserved for the EmbCTM to provide a unique identifier template for the Thing.
- AppTMs **may** use context extensions and semantic annotations to include additional metadata about the Thing into the model.

## AppTM Examples

### Generic Temperature Sensor Application TM

```json
{
    "@context": [
        "https://www.w3.org/2022/wot/td/v1.1",
        {
            "om2": "http://www.ontology-of-units-of-measure.org/resource/om-2/"
        }
    ],
    "@type": "tm:ThingModel",
    "title": "Generic Temperature Sensor",
    "description": "A generic temperature sensor",
    "version": {
        "model": "0.1.0"
    },
    "properties": {
        "temperature": {
            "type": "number",
            "unit": "om2:degreeCelsius",
            "readOnly": true,
            "writeOnly": false,
            "description": "Temperature measured by the sensor"
        }
    }
}
```

### MQTT Temperature Sensor Application TM

``` json
{
    "@context": [
        "https://www.w3.org/2022/wot/td/v1.1",
        "https://raw.githubusercontent.com/w3c/wot-binding-templates/refs/heads/main/bindings/protocols/mqtt/context.jsonld"
    ],
    "@type": "tm:ThingModel",
    "title": "MQTT Temperature Sensor",
    "version": {
        "model": "0.1.0"
    },
    "links": [
        {
            "rel": "tm:submodel",
            "href": "https://example.org/wot/thing-models/platforms/temperature-and-humidity-sensor-unit.tm.jsonld",
            "type": "application/tm+json",
            "instanceName": "ssa:platform"
        },
        {
            "rel": "tm:submodel",
            "href": "https://example.org/wot/thing-models/ssa-embedded-core/ssa-core.tm.jsonld",
            "type": "application/tm+json",
            "instanceName": "ssa:runtime"
        },
        {
            "rel": "tm:extends",
            "href": "https://example.org/wot/thing-models/generic-temperature-sensor.tm.jsonld",
            "type": "application/tm+json"
        }
    ],
    "properties": {
        "temperature": {
            "observable": true,
            "forms": [
                {
                    "href": "mqtt://{{MQTT_BROKER_ADDR}}",
                    "mqv:filter": "ssa/{{THING_UUID_V4}}/properties/mqtt-temp-sensor/temperature",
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

# Platform Thing Model

Referenced by the AppTM, the Platform Thing Model (PlatTM) models the computational platform running the SSA Thing and its peripherals. 

For instance, the temperature sensor in the example above may be implemented using a Raspberry Pi Pico W coupled with an analog temperature sensor.
The Platfrom Thing Model for this device should, therefore, be the composition of a TM for the Raspberry Pi Pico W and a TM for the analog temperature sensor being used.

As a general rule of thumb, Platform Thing Models should strive for a high level of detail in order to provide the network with relevant data about the hardware on the field.
While this category of Thing Models may initially only serve as human-readable metadatafor users and developers, future work might enable analytics or code-generation mechanisms based on this information.
As such, the PlatTMs stored in an SSA Network should be sufficiently detailed to allow this research direction.
A good approach might be to create PlatTMs as a sort of WoT/JSON-LD representation of the [Devicetree Project](https://www.devicetree.org/)

## PlatTM Modeling Rules

- The PlatTM **must** include a "title" field to describe the Thing Model.
- The PlatTM "title" field **should** be unique across the network when converted to lower-kebab-case.
- The PlatTM **must** include a "version" field to track changes to the model.
- The AppTM **must not** include any "id" field, as this is reserved for the EmbCTM to provide a unique identifier template for the Thing.
- The PlatTM **should** only contain Property Affordances and no other kind of Interaction Affordance.
- PlatTM Property Affordances **should** have the `"readOnly"` field set to `true`.

## PlatTM Examples

### Temperature And Humidity Sensor Unit

```json
{
    "@context": [
        "https://www.w3.org/2022/wot/td/v1.1"
    ],
    "@type": "tm:ThingModel",
    "title": "Temperature and Humidity Sensor Unit",
    "description": "A temperature sensor unit composed of a Raspberry Pi Pico W and a Grove DHT11 sensor",
    "version": {
        "model": "0.1.0"
    },
    "links": [
        {
            "rel": "tm:submodel",
            "href": "https://example.org/wot/thing-models/sensors/grove-dht11.tm.jsonld",
            "type": "application/tm+json",
            "instanceName": "grove-dht11"
        },
        {
            "rel": "tm:submodel",
            "href": "https://example.org/wot/thing-models/platforms/raspberry-pi-pico-w.tm.jsonld",
            "type": "application/tm+json",
            "instanceName": "rpi-pico-w"
        }
    ],
}
```

### Grove Temperature & Humidity Sensor

``` json
{
    "@context": [
        "https://www.w3.org/2022/wot/td/v1.1",
        {
            "om2": "http://www.ontology-of-units-of-measure.org/resource/om-2/"
        },
    ],
    "@type": "tm:ThingModel",
    "title": "Grove DHT11 Temperature and Humidity Sensor",
    "description": "A Grove DHT11 temperature and humidity sensor",
    "version": {
        "model": "0.1.0"
    },
    "properties": {
        "temperature": {
            "description": "Temperature measured by the sensor in degrees Celsius",
            "type": "number",
            "readOnly": true,
            "minimum": 0,
            "maximum": 50
                "unit": "om2:degreeCelsius",
        },
        "humidity": {
            "description": "Relative humidity measured by the sensor in percentage"
            "type": "integer",
            "readOnly": true,
            "minimum": 20,
            "maximum": 90,
            "unit": "om2:percent",
        }
    }
}
```

---


The EmbCTM models the specific instance of the SSA Embedded Core (SSAEmbC) instance running on the IoT device. The EmbCTM dictates the core interaction affordances implemented by the SSA Thing, independent of the specific application. (**TODO: insert wiki link**)

3. The AppTM models the application code running on the SSAEmbC instance and its interaction affordances. Mutations of the AppTM can be requested according to the SSA Thing Model Mutation Protocol (**TODO: insert wiki link**) to trigger application code updates and configuration changes in SSA Things.

2. Application Thing Model:
    - The AppTM **must** include at least two entries in the "links" section for the PlatTM and the EmbCTM.
    - The AppTM **must** conform to the same protocol bindings utilized by the EmbCTM, if applicable.
    - The PlatTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"platform"`.
    - The EmbCTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"SSAEmbC"`.

3. SSA Embedded Core Thing Model:
    - The EmbCTM **must** include at least one entry in the "links" that point to the EdgeConTM.
    - The EdgeConTM link relation **must** be `"controlledBy"`, and the link instance name **should** be `"SSAEdgeCon"`.
    - EmbCTMs which include protocol-specific bindings **should** link to a protocol-agnostic EmbCTM used as a reference, using the link relation `"tm:extends"`.
### Examples

For instance, the AppTM for an SSA Temperature Sensor could be composed as such:

The base Thing models, in this case, are the SSA uMQTT Embedded Core (instance name SSAEmbC) and the Raspberry Pi Pico W Thing Model (instance name platform)
The uMQTT Embedded Core is an implementation of the [Micropython Embedded Core](https://github.com/dvalnn/SmartSensorActuator/blob/main/thing_models/ssa_core.tm.json) 
Using MQTT as the communication protocol and JSON as the serialization format.

Regarding application-specific affordances, this TM lists only the "temperature" property, which WoT clients may read or observe. For more context, see the 
[WoT MQTT Protocol Binding Template](https://w3c.github.io/wot-binding-templates/bindings/protocols/mqtt/index.html)


