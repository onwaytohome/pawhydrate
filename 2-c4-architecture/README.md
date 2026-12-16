# Task 2 - C4 Architecture Diagram

## PawHydrate - Smart Pet Hydration Monitoring System

The architecture of PawHydrate is presented using the C4 model.

## C4 Level 1 - System Context Diagram

This diagram shows the interaction between the pet owner, the PawHydrate cloud platform and the smart pet station.

![System Context Diagram](system-context.png)

## C4 Level 2 - Container Diagram

This diagram presents the internal structure of the cloud platform, including the MQTT broker, web application, REST API and telemetry database.

![Container Diagram](container-diagram.png)

## Proposed Technologies

- Python
- Flask
- Mosquitto MQTT Broker
- Microsoft Azure VM
- Azure PostgreSQL

## Communication Protocols

- MQTTS / JSON
- HTTPS
- SQL over TLS

