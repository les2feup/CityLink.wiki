# Introduction

The **Smart Sensor Actuator** (SSA) project builds on the [**W3C Web of Things** (WoT)](https://www.w3.org/WoT/) standard and proposes a [[Thing Model Framework | https://github.com/dvalnn/SmartSensorActuator/wiki/Thing-Model-Framework]] for large-scale (Industrial) Internet of Things deployments.

The SSA architecture has two main components: the _Embedded Core_ and the _Edge Connector_.

The Smart Sensor Actuator Embedded Core (EmbC) is a software component that (typically) targets low-power embedded platforms and provides a runtime for the development of SSA-WoT applications. SSA-WoT applications are  
The main design philosophy for this component is to facilitate the development of applications that exchange information according to WoT's Interaction Affordances API. Devices that run the SSA-EmbC are designated as SSA Things.
- The SSA Edge Connector (EdgeC) is meant to be deployed at network edge nodes to automate the discovery and configuration of (new) SSA Things and to instantiate the Thing Descriptions of SSA Things based on the TM representing their functionality.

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

# Top-level Architecture Overview

A Smart Sensor Actuator network is comprised of (various) edge node(s) that interact with SSA Things deployed on the field via compatible SSA Edge Connector instances.