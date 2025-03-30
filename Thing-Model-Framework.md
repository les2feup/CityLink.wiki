# Overview

While the Thing Model (TM) is only an (optional) extension of the [WoT Thing Description specification](https://www.w3.org/TR/wot-thing-description11/), it takes a central role in the Smart Sensor Actuator Architecture. 
Every IoT device implementing the Smart Sensor Actuator framework (a.k.a SSA Thing) must be associated with a valid SSA Application Thing Model (AppTM). This Thing Model dictates what features the Thing implements and provides the template used to instantiate the Things' Thing Description.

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
For instance, an MQTT-specific AppTM can extend a generic AppTM with metadata related to the [MQTT binding protocol template](https://w3c.github.io/wot-binding-templates/bindings/protocols/mqtt/index.html). Things Descriptions that instantiate this composed AppTM will inherit all affordances from the generic AppTM, with the additional metadata required to interact with the Thing via MQTT added on top.

An AppTM models the functionality of an application meant to run on an SSAEmbC instance and its interaction affordances.
An Instanced Thing can be reconfigured by requesting a change of the AppTM that it points to.
The SSA Network will then (try to) update the Thing's application code and configuration to match the new AppTM and re-register the Thing with the updated TD.
This process is known as the SSA Thing Mutation Protocol (**TODO: insert wiki link**).

## Application Thing Model Constraints

- AppTMs **must** include at least two entries in the `"links"` section for the PlatTM and the EmbCTM.
- AppTMs **must** conform to the same protocol bindings utilized by the EmbCTM.
- The PlatTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"ssa:platform"`.
- The EmbCTM link relation **should** be `"tm:submodel"`, and the link instance name **should** be `"ssa:runtime"`.
- AppTMs **must** include a `"title"` field to describe the Thing Model.
- AppTMs **must** include a `"version"` field to track changes to the model.
- AppTMs' `"title"` field **should** be unique across the network When converted to lower-kebab-case.
- AppTMs **must not** include an `"id"` field, as this is reserved for the EmbCTM to provide a unique identifier template for the Thing.
- AppTMs **may** use context extensions and semantic annotations to include additional metadata about the Thing into the model.

## Application Thing Model Examples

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
Therefore, the Platform Thing Model for this device should be the composition of a TM for the Raspberry Pi Pico W and a TM for the analog temperature sensor being used.

As a general rule of thumb, Platform Thing Models should strive for a high level of detail to provide the network with relevant data about the hardware on the field.
While this category of Thing Models may initially only serve as human-readable metadata for users and developers, future work might enable analytics or code-generation mechanisms based on this information.
As such, the PlatTMs stored in an SSA Network should be sufficiently detailed to allow this research direction.

## Platform Thing Model Constraints

- PlatTMs **must** include a `"title"` field to describe the Thing Model.
- PlatTMs' `"title"` field **should** be unique across the network when converted to lower-kebab-case.
- PlatTMs **must** include a `"version"` field to track changes to the model.
- PlatTMs **must not** include any `"id"` field, as this is reserved for the EmbCTM to provide a unique identifier template for the Thing.
- PlatTMs **should** only contain Property Interaction Affordances
- PlatTMs' Property Affordances **should** have the `"readOnly"` field set to `true`.
- PlatTMs' Property Affordances **should** have the `"writeOnly"` field set to `false`.
- PlatTMs **may** use context extensions and semantic annotations to include additional metadata about the Thing into the model.

## Platform Thing Model Examples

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

# SSA Embedded Core Thing Model

An SSA Embedded Core Thing Model (EmbCTM) models the specific instance of the SSA Embedded Core Runtime implemented on the IoT device and its core interaction affordances regardless of the application-specific features.

EmbCTMs can be protocol-specific extensions of a more generic EmbCTM, designated as "SSA Core Base" in the diagram above.
"Base" EmbCTMs help model SSA Runtimes that support multiple communication protocols, such as MQTT, CoAP, HTTP, etc., or a "family" of SSA Runtimes that share standard features and affordances.

For instance, an SSA Embedded Core Runtime developed in micropython could support various communication protocols over different interfaces.
In this case, the "core" runtime affordances would be modeled in a generic EmbCTM, while the protocol-specific bindings would be modeled in separate EmbCTMs that extend the "core" EmbCTM.

Another use case for generic EmbCTMs is to model the core feature set desired for all devices in the network, such as a standard set of security features or a common set of device management affordances.
All concrete EmbCTMs in the network (and, by extension, their concrete software implementations) would then extend this "top-level" EmbCTM to ensure that all devices in the network support the same core features.

Finally, all software implementations of the SSA Embedded Core Runtime should conform to the [SSA Runtime Guidelines](link here) regardless of the specific features modeled in the EmbCTM.

## SSa Embedded Core Thing Model Constraints

- EmbCTMs **must** provide an `"id"` field as a template string, with placeholders for the Thing's id when instantiated.
- EmbCTMs **may** provide the `"id"` field indirectly by extending a base EmbCTM that provides the template string.
- EmbCTMs **must** include a `"title"` field to describe the Thing Model.
- EmbCTMs' `"title"` field **should** be unique across the network when converted to lower-kebab-case.
- EmbCTMs **must** include a `"version"` field to track changes to the model.
- EmbCTMs that provide protocol-specific bindings **may** link to a protocol-agnostic EmbCTM used as a reference, using the link relation `"tm:extends"`.
- EmbCTMs that provide protocol-specific bindings **must** link to their compatible EdgeConTM using the link relation `"controlledBy"`.
- EmbCTMs **may** use context extensions and semantic annotations to include additional metadata about the Thing into the model.

TODO: Add EmbCTM examples

# Edge Connector Thing Model

An Edge Connector Thing Model (EdgeConTM) models the SSA Edge Connector, a software component meant to be deployed at the network's edge nodes to manage the lifecycle of SSA Things deployed in the field.
In typical operation, the Edge Connector is responsible for registering, updating (mutating), and deregistering SSA Things in the network, as described in the SSA Thing Registration Protocol (**TODO: insert wiki link**) and the SSA Thing Mutation Protocol (**TODO: insert wiki link**).

Edge connectors may also operate in "Proxy" or "Gateway" mode as intermediaries between the network's core and the field devices. This is useful when the field devices are not directly reachable from the core network or when the field devices are not capable of directly interacting with the core network via WoT protocols.

Edge connector Thing Models should outline the API endpoints and interaction affordances that the Edge Connector exposes to the network's core and the API endpoints and interaction affordances that the Edge Connector uses to interact with the field devices.

## Edge Connector Thing Model Constraints

- EdgeConTMs **must** include a `"title"` field to identify the Thing Model.
- EdgeConTMs **must** include protocol bindings for all supported communication protocols.
- EdgeConTMs **must** specify the affordance APIs for the lifecycle management of SSA Things.
- EdgeConTMs **must** specify the affordance APIs for the proxy mode of operation, if applicable.
- EdgeConTMs **may** include additional affordances for device management, security, and other features.
- EdgeConTMs **may** use context extensions and semantic annotations to include additional metadata about the Thing into the model.
