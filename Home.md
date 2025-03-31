# Introduction

The **Smart Sensor Actuator** (SSA) project builds on the [**W3C Web of Things** (WoT)](https://www.w3.org/WoT/) standard and proposes a [[Thing Model Framework | https://github.com/dvalnn/SmartSensorActuator/wiki/Thing-Model-Framework]] for large-scale (Industrial) Internet of Things deployments.

The SSA architecture has two main components: the _SSA Embedded Core_ and the _SSA Edge Connector_.

The Smart Sensor Actuator Embedded Core (EmbC) is a software component (typically) developed for low-power embedded platforms that provides a runtime for SSA-WoT applications.
SSA-WoT applications are pieces of software that implement a core set of functionality to interact with SSA Edge Connector nodes and provide communication APIs based on WoT Interaction Affordances.
IoT devices that run an SSA Embedded Core instance are designated as SSA Things.

A Smart Sensor Actuator Edge Connector manages the lifecycle of SSA Things in the network, instantiates Thing Descriptions, and hosts proxy interfaces for Things that cannot directly communicate via WoT protocols.

# Top-Level System Architecture

The following component diagrams outline an SSA Network's basic elements in proxy and non-proxy modes.

[[ https://github.com/dvalnn/SmartSensorActuator/blob/main/uml/component_selfd.png | non-proxy mode class diagram ]]
[[ https://github.com/dvalnn/SmartSensorActuator/blob/main/uml/component_proxy.png | proxy mode class diagram ]]

# Feature Overview

SSA-IoT networks that operate according to the benefit from the following feature set:
- **Semantic interoperability of data**, facilitated by JSON-LD and the WoT context.
- **Standardized communication interfaces** between IoT devices powered by the WoT's properties-actions-events paradigm.
- **Automated bootstrapping** of new devices into the network via the SSA Edge Connectors and the SSA registration protocol.
- **Over-the-air updates** of application code and/or device configuration-

SSA IoT Networks also benefit from all the advantages of using Linked Data and the WoT. These include:
- The ability to dynamically discover and filter devices connected to the networks based on their characteristics.
- Compatibility with graph and linked data database engines.
- The ability to use semantic search APIs such as SPARQL.
- Easy extension and evolution of existing data models by integrating different Web Ontologies.