## Architecture Overview

The **Smart Sensor Actuator (SSA)** project builds on the **W3C Web of Things (WoT)** standard and proposes a **Thing Model (TM)** centric
framework for large-scale (I)IoT deployments.

The SSA architecture has two main components: the _Embedded Core_ and the _Edge Connector_.
- The Smart Sensor Actuator Embedded Core (SSA-EmbC) outlines a platform-agnostic interaction model and API for IoT end devices (typically low-power
embedded platforms). The main design philosophy for this component is to facilitate the development of applications that exchange information according
to WoT's Interaction Affordances API. Devices that run the SSA-EmbC are designated as SSA Things.
- The SSA Edge Connector (EdgeC) is meant to be deployed at network edge nodes to automate the discovery and configuration of (new) SSA Things and
to instantiate the Thing Descriptions of SSA Things based on the TM representing their functionality.

IoT networks that operate according to the benefit from the following feature set:
- **Semantic interoperability of data**, facilitated by JSON-LD, RDF, and the WoT context.
- **Standardized communication interfaces** between IoT devices powered by the WoT's properties-actions-events paradigm.
- **Automated bootstrapping** of new devices into the network via the SSA Edge Connectors and the registration protocol.
- **Over-the-air updates** of application code and/or device configuration using the tools provided by the SSA Embedded Core.

SSA IoT Networks also benefit from all the advantages of using Linked Data and the WoT. These include:
- The ability to dynamically discover and filter devices connected to the networks based on their characteristics.
- Easy data model extension via the JSON-LD context.
- Compatibility with graph and linked data database engines and the SPARQL semantic search API.
- Data interoperability with external networks or services without compromising semantic integrity.

### SSA Network Components

Apart from the Embedded Core runtime and the Edge Connector, a Smart Sensor Actuator network counts on more building blocks to enable its operation.

An SSA Network depends on a (centralized) registry for the Thing Models available to the network. This registry must be accessible to the edge nodes 
of the network so that Thing Models can be fetched and used to instantiate Thing Descriptions.
The thing registry can also store Thing Description instances depending on the concrete network architecture. This way, a thing registry can act as a
top-level Thing Description Server or Thing Description Directory, per the W3C Web of Things Discovery specification.

Another dependency is a (centralized) application code registry. This component stores application code that implements the functionality described 
by its attributed Thing Model. The application code can then be pushed to connected SSA Things as part of the registration and bootstrap process or
as part of a dynamic reconfiguration request.

The component diagram below highlights a possible deployment scenario for these components.

![Non-proxy deployment](uml/component_selfd.png)
