# Software Requirements Specification (SRS)

## Watairmosphere Sensor Monitoring System

**Version:** 1.0
**Date:** August 2026
**Status:** Draft

---

## Table of Contents

1. [Introduction](#1-introduction)

   1. [Purpose](#11-purpose)
   2. [Scope](#12-scope)
   3. [Definitions and Acronyms](#13-definitions-and-acronyms)
   4. [References](#14-references)
2. [Overall Description](#2-overall-description)

   1. [Product Perspective](#21-product-perspective)
   2. [User Characteristics](#22-user-characteristics)
   3. [Operating Environment](#23-operating-environment)
   4. [Product Features](#24-product-features)
   5. [Constraints and Assumptions](#25-constraints-and-assumptions)
3. [System Features](#3-system-features)

   1. [Sensor Setup Management](#31-sensor-setup-management)
   2. [Sensor Data Ingestion](#32-sensor-data-ingestion)
   3. [Real-Time Monitoring](#33-real-time-monitoring)
   4. [Data Storage and Retrieval](#34-data-storage-and-retrieval)
   5. [API and Documentation](#35-api-and-documentation)
   6. [Authentication and Authorization](#36-authentication-and-authorization)
4. [Non-Functional Requirements](#4-non-functional-requirements)

   1. [Performance](#41-performance)
   2. [Security](#42-security)
   3. [Scalability](#43-scalability)
   4. [Availability and Reliability](#44-availability-and-reliability)
   5. [Data Retention](#45-data-retention)
5. [Hardware and Sensor Specification](#5-hardware-and-sensor-specification)
6. [Acceptance Criteria](#6-acceptance-criteria)
7. [Recommendations for Future Improvement](#7-recommendations-for-future-improvement)
8. [Document History](#8-document-history)

---

# 1. Introduction

## 1.1 Purpose

Watairmosphere is a full-stack sensor monitoring web application designed to monitor and manage physical sensor devices across multiple environments.

The system enables users to configure sensor setups, monitor current sensor readings, receive threshold-based alerts, and retrieve historical measurement data.

Sensor measurements are collected by ESP32-based devices and transmitted to the Watairmosphere backend using the MQTT protocol. The .NET backend acts as both the MQTT broker and the application backend. It receives, validates, processes, and stores incoming sensor measurements and provides them through the web application and RESTful API.

This Software Requirements Specification (SRS) defines the functional and non-functional requirements of the Watairmosphere system.

## 1.2 Scope

The Watairmosphere system provides the following core capabilities:

* Management of multiple sensor setups.
* Configuration and management of individual sensors.
* MQTT broker functionality for ESP32-based sensor devices.
* Collection of sensor measurements from ESP32 devices via MQTT.
* Validation and processing of incoming sensor data.
* Real-time monitoring of sensor readings.
* Threshold-based monitoring and alerts.
* Persistent storage of sensor measurements.
* Retrieval and visualization of historical sensor data.
* RESTful API endpoints for external integrations.
* OpenAPI-based API documentation.
* Interactive API exploration through Scalar.

The system is intended to support different monitoring environments, including but not limited to:

* Fish tanks and aquariums.
* Gardens and greenhouses.
* Indoor environments.
* Other environments requiring continuous environmental monitoring.

## 1.3 Definitions and Acronyms

| Term               | Definition                                                                                                                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Setup**          | A logical monitoring environment containing one or more sensors, e.g. "Living Room Fish Tank".                                                                               |
| **Sensor**         | A physical or logical measurement device that provides environmental data.                                                                                                   |
| **Sensor Reading** | A measured value produced by a sensor at a specific point in time.                                                                                                           |
| **ESP32**          | A microcontroller platform used to collect sensor measurements and communicate with the Watairmosphere backend.                                                              |
| **MQTT**           | Message Queuing Telemetry Transport, a lightweight publish/subscribe messaging protocol commonly used for IoT communication.                                                 |
| **MQTT Broker**    | A service that receives MQTT messages from publishers and distributes them to subscribers. In Watairmosphere, the MQTT broker functionality is provided by the .NET backend. |
| **MQTT Topic**     | A named communication channel used by MQTT clients to publish and receive messages.                                                                                          |
| **Threshold**      | A configured upper or lower limit used to determine whether a sensor reading is outside an acceptable range.                                                                 |
| **API**            | Application Programming Interface used to communicate with the Watairmosphere backend.                                                                                       |
| **REST**           | Representational State Transfer, an architectural style used for HTTP-based APIs.                                                                                            |
| **OpenAPI**        | A standardized specification for describing RESTful APIs.                                                                                                                    |
| **RBAC**           | Role-Based Access Control.                                                                                                                                                   |
| **JWT**            | JSON Web Token used for authentication and authorization.                                                                                                                    |
| **Admin**          | A user with full system configuration and management permissions.                                                                                                            |
| **Monitor**        | A user primarily responsible for monitoring sensor data.                                                                                                                     |

## 1.4 References

* ASP.NET Core documentation: Microsoft .NET documentation.
* OpenAPI Specification: standard API description format.
* Scalar documentation: interactive API reference and documentation interface.
* MQTT specification: OASIS MQTT standard.

---

# 2. Overall Description

## 2.1 Product Perspective

Watairmosphere is implemented as a web-based application following a monolithic backend architecture.

The .NET backend combines the MQTT broker functionality with the application logic, REST API, authentication, authorization, sensor data processing, alert processing, and database access.

ESP32-based sensor devices communicate directly with the Watairmosphere backend using MQTT.

The initial system architecture consists of:

| Component            | Technology                            |
| -------------------- | ------------------------------------- |
| Sensor Device        | ESP32                                 |
| Sensor Communication | MQTT                                  |
| MQTT Broker          | Watairmosphere .NET Backend           |
| Backend              | ASP.NET Core                          |
| Programming Language | C#                                    |
| Runtime              | .NET 10                               |
| Database             | MySQL                                 |
| API Style            | REST                                  |
| API Specification    | OpenAPI                               |
| API Documentation    | Scalar                                |
| Containerization     | Docker                                |
| Local Hosting        | ASP.NET Core development server / IIS |

The backend is responsible for:

* Providing MQTT broker functionality.
* Accepting MQTT connections from ESP32 devices.
* Receiving sensor measurements through MQTT.
* Validating incoming sensor data.
* Processing sensor measurements.
* Evaluating configured thresholds.
* Persisting sensor readings.
* Providing data through the REST API.
* Providing authentication and authorization.
* Providing sensor monitoring functionality.

### Sensor Data Communication

ESP32-based sensor devices collect measurements from connected physical sensors and publish the measurements to MQTT topics exposed by the Watairmosphere backend.

The Watairmosphere backend acts as the MQTT broker and receives messages published by the ESP32 devices.

The backend processes incoming MQTT messages and associates each measurement with the corresponding sensor and setup. Valid measurements are persisted and made available to the monitoring and API components.

The communication architecture is divided into two primary interfaces:

| Interface                           | Protocol  | Purpose                                                           |
| ----------------------------------- | --------- | ----------------------------------------------------------------- |
| ESP32 → Watairmosphere Backend      | MQTT      | Publish sensor measurements                                       |
| Web Client → Watairmosphere Backend | REST/HTTP | Configuration, monitoring, historical data, and system management |

### System Architecture

```text
┌──────────────────┐
│      ESP32       │
│                  │
│ ┌──────────────┐ │
│ │   Sensors    │ │
│ └──────────────┘ │
└────────┬─────────┘
         │
         │ MQTT
         ▼
┌─────────────────────────────────┐
│     Watairmosphere Backend      │
│                                 │
│ ┌─────────────────────────────┐ │
│ │        MQTT Broker          │ │
│ └──────────────┬──────────────┘ │
│                │                │
│ ┌──────────────▼──────────────┐ │
│ │   MQTT Message Processing   │ │
│ └──────────────┬──────────────┘ │
│                │                │
│ ┌──────────────▼──────────────┐ │
│ │     Data Validation         │ │
│ │     Alert Processing        │ │
│ │     Sensor Management       │ │
│ └──────────────┬──────────────┘ │
│                │                │
│ ┌──────────────▼──────────────┐ │
│ │         REST API            │ │
│ │ Authentication / RBAC       │ │
│ └──────────────┬──────────────┘ │
└────────────────┼────────────────┘
                 │
                 ▼
           ┌────────────┐
           │   MySQL    │
           └────────────┘

┌──────────────────┐
│    Web Client    │
│ / API Consumer   │
└────────┬─────────┘
         │ REST/HTTP
         ▼
┌─────────────────────────────────┐
│     Watairmosphere Backend      │
└─────────────────────────────────┘
```

## 2.2 User Characteristics

The system defines two primary user roles.

| User Type   | Description                                                         | Access Level                      |
| ----------- | ------------------------------------------------------------------- | --------------------------------- |
| **Admin**   | Responsible for configuring and managing the monitoring system.     | Full access                       |
| **Monitor** | Responsible primarily for monitoring sensor data and system status. | Read-only or limited write access |

The exact permissions assigned to each role shall be enforced through role-based authorization.

## 2.3 Operating Environment

The application shall support deployment in the following environments.

### Development

* Local development machine.
* ASP.NET Core development server.
* Local MySQL instance or Dockerized MySQL.
* Watairmosphere backend acting as MQTT broker.
* Docker-based application deployment.
* ESP32-based sensor devices connected to the development network.

### Production

* Linux or Windows server environment.
* Docker container deployment.
* MySQL database.
* Watairmosphere backend providing MQTT broker functionality.
* Reverse proxy/load balancer where required.
* ESP32-based sensor devices connected through a network capable of reaching the Watairmosphere backend.

The application should be designed so that the backend and database can be deployed independently.

## 2.4 Product Features

At a high level, Watairmosphere provides:

1. Sensor setup management.
2. Sensor configuration.
3. MQTT broker functionality for ESP32 devices.
4. ESP32 sensor data ingestion via MQTT.
5. Sensor data validation and processing.
6. Real-time sensor monitoring.
7. Threshold monitoring and alerts.
8. Historical data storage.
9. Historical data visualization.
10. REST API access.
11. OpenAPI documentation.
12. Interactive Scalar API documentation.
13. Authentication and role-based authorization.

## 2.5 Constraints and Assumptions

The following constraints and assumptions apply to the current version:

* ESP32-based sensor devices collect and publish sensor measurements using MQTT.
* ESP32 devices require network connectivity to reach the Watairmosphere backend.
* The Watairmosphere backend provides the MQTT broker functionality.
* No external MQTT broker is required for the initial system architecture.
* MQTT messages shall contain sufficient information to identify the originating sensor and its measurement.
* Sensors are assumed to provide valid measurement values; however, the backend shall validate incoming data before persistence.
* Sensor communication and hardware-specific drivers may depend on the selected sensor model.
* MySQL is used as the primary persistent data store.
* Authentication is based on JWT/OAuth2-compatible mechanisms.
* Real-time updates may require a persistent communication mechanism such as WebSockets or SignalR.
* The initial implementation is designed as a monolithic application but should not prevent future service separation.

---

# 3. System Features

## 3.1 Sensor Setup Management

### FEA-01 — Create Setup

**Priority:** High

The system shall allow an Admin to create a new sensor setup.

A setup shall contain at least:

* A unique name.
* A description or optional metadata.
* One or more sensor configurations.
* Optional threshold configurations.

**Example:** "Living Room Fish Tank".

### FEA-02 — Delete Setup

**Priority:** Medium

The system shall allow an Admin to delete an existing sensor setup.

Deleting a setup shall either:

* permanently delete its associated configuration and data, or
* follow the configured data-retention policy.

The deletion behavior shall be explicitly defined before production deployment.

### FEA-03 — Configure Sensors

**Priority:** High

The system shall allow an Admin to add and configure sensors within a setup.

A sensor configuration shall support, where applicable:

* Sensor type.
* Sensor model.
* Measurement unit.
* Measurement range.
* Sampling interval.
* MQTT topic or topic identifier.
* Threshold values.
* Sensor-specific configuration parameters.

The system shall validate sensor configuration before saving it.

### FEA-04 — Update Sensor Configuration

**Priority:** Medium

The system shall allow an Admin to modify existing sensor configurations.

Changes shall be validated before being persisted.

---

## 3.2 Sensor Data Ingestion

### FEA-05 — Receive Sensor Readings via MQTT

**Priority:** High

The Watairmosphere backend shall provide MQTT broker functionality for ESP32-based sensor devices.

The system shall accept sensor measurements published by authorized ESP32 devices through MQTT.

Each MQTT message shall contain sufficient information to identify:

* The sensor.
* The associated setup.
* The measurement type.
* The measured value.
* The measurement timestamp, where provided.

The backend shall validate incoming MQTT messages before processing them.

Valid sensor readings shall be forwarded to the data persistence and monitoring components.

Invalid or malformed messages shall be rejected and logged without interrupting the processing of valid messages.

### FEA-06 — Process Sensor Readings

**Priority:** High

The system shall process valid sensor readings received through MQTT.

Processing shall include, where applicable:

* Validation of measurement values.
* Association with the configured sensor.
* Association with the corresponding setup.
* Unit validation.
* Timestamp processing.
* Threshold evaluation.
* Persistence of the measurement.

The system shall prevent invalid sensor readings from being persisted as valid measurements.

---

## 3.3 Real-Time Monitoring

### FEA-07 — Live Data Feed

**Priority:** High

The system shall display the latest available readings from active sensors.

The monitoring dashboard shall display, where applicable:

* Current sensor value.
* Unit of measurement.
* Timestamp of the latest reading.
* Sensor status.
* Threshold status.

The dashboard shall receive updated sensor values within the defined real-time performance target.

### FEA-08 — Threshold Alerts

**Priority:** High

The system shall detect when a sensor reading exceeds a configured threshold.

Thresholds may include:

* Minimum value.
* Maximum value.

When a threshold is breached, the system shall generate an alert.

An alert shall contain at least:

* Sensor identifier.
* Setup identifier.
* Measured value.
* Configured threshold.
* Timestamp.
* Alert type or severity.

### FEA-09 — Historical Charts

**Priority:** Medium

The system shall provide graphical visualization of historical sensor readings.

Users shall be able to select a time range and view sensor measurements as time-series data.

---

## 3.4 Data Storage and Retrieval

### FEA-10 — Log Sensor Readings

**Priority:** High

The system shall persist valid sensor readings with a timestamp.

Each stored reading shall contain at least:

* Sensor identifier.
* Setup identifier.
* Measurement value.
* Measurement unit.
* Timestamp.

The system shall ensure that sensor readings are associated with the correct sensor and setup.

### FEA-11 — Query Historical Data

**Priority:** Medium

The system shall allow users to retrieve historical sensor readings.

Queries shall support filtering by:

* Setup.
* Sensor.
* Date/time range.
* Measurement type.

The API shall support pagination or another mechanism to prevent excessively large responses.

---

## 3.5 API and Documentation

### FEA-12 — REST API

**Priority:** High

The system shall provide RESTful API endpoints for managing and retrieving:

* Setups.
* Sensors.
* Sensor configurations.
* Sensor readings.
* Alerts.
* Historical data.

API endpoints shall use appropriate HTTP methods and status codes.

### FEA-13 — OpenAPI Specification

**Priority:** Medium

The system shall expose an automatically generated OpenAPI specification describing the available REST API endpoints.

The specification shall document:

* Endpoints.
* HTTP methods.
* Request parameters.
* Request bodies.
* Response models.
* HTTP status codes.
* Authentication requirements.

### FEA-14 — Scalar API Interface

**Priority:** Low

The system shall provide an interactive API documentation interface using Scalar.

The interface should be primarily enabled in development and testing environments.

Production exposure shall be configurable and protected where necessary.

---

## 3.6 Authentication and Authorization

### FEA-15 — User Authentication

**Priority:** High

The system shall authenticate users before granting access to protected resources.

Authentication shall use a JWT/OAuth2-compatible mechanism.

### FEA-16 — Role-Based Authorization

**Priority:** High

The system shall enforce access permissions based on user roles.

At minimum, the following roles shall be supported:

* Admin.
* Monitor.

Administrative operations shall be restricted to authorized users.

### FEA-17 — MQTT Device Authentication

**Priority:** High

The system shall authenticate ESP32 devices before accepting MQTT connections or sensor measurements.

Each authorized device shall have a unique identity or credential.

Unauthorized devices shall not be permitted to publish sensor measurements.

---

# 4. Non-Functional Requirements

## 4.1 Performance

| ID         | Requirement                                           | Target                    |
| ---------- | ----------------------------------------------------- | ------------------------- |
| **NFR-01** | API response time for normal single-resource requests | < 50 ms under normal load |
| **NFR-02** | Maximum concurrent users                              | ≥ 100                     |
| **NFR-03** | Real-time dashboard update delay                      | ≤ 2 s                     |
| **NFR-04** | Threshold alert processing delay                      | ≤ 3 s                     |
| **NFR-05** | Standard API request timeout                          | ≤ 5 s                     |
| **NFR-06** | Bulk operation timeout                                | ≤ 10 s                    |
| **NFR-07** | MQTT message processing delay                         | ≤ 1 s under normal load   |

Performance targets shall be measured under a defined representative load.

## 4.2 Security

| ID         | Requirement             | Target                                                                            |
| ---------- | ----------------------- | --------------------------------------------------------------------------------- |
| **NFR-08** | User authentication     | JWT/OAuth2-compatible authentication                                              |
| **NFR-09** | User authorization      | Role-Based Access Control                                                         |
| **NFR-10** | Protected API endpoints | Enforced using ASP.NET Core authorization                                         |
| **NFR-11** | Transport security      | HTTPS required in production                                                      |
| **NFR-12** | MQTT security           | MQTT connections shall use authentication and encrypted transport where supported |
| **NFR-13** | MQTT authorization      | Devices shall only be permitted to publish to authorized MQTT topics              |
| **NFR-14** | Credential storage      | Passwords and secrets must never be stored in plaintext                           |

Sensitive configuration values, including database credentials, MQTT credentials, and JWT signing keys, shall be supplied through secure configuration mechanisms such as environment variables or secret management systems.

## 4.3 Scalability

| ID         | Requirement          | Target                                                                                              |
| ---------- | -------------------- | --------------------------------------------------------------------------------------------------- |
| **NFR-15** | Horizontal scaling   | Application instances can be added behind a load balancer                                           |
| **NFR-16** | Database scalability | Database queries shall be optimized for increasing data volume                                      |
| **NFR-17** | Sensor scalability   | The system shall support adding additional sensor setups without requiring architectural changes    |
| **NFR-18** | MQTT scalability     | The backend shall support the expected number of connected ESP32 devices and published measurements |

The application should avoid storing session-specific state exclusively in application memory when horizontal scaling is required.

## 4.4 Availability and Reliability

| ID         | Requirement                             | Target                                                                                        |
| ---------- | --------------------------------------- | --------------------------------------------------------------------------------------------- |
| **NFR-19** | Sensor data persistence                 | Successfully received readings shall be persisted                                             |
| **NFR-20** | Temporary sensor communication failures | The system shall detect and represent unavailable sensors                                     |
| **NFR-21** | MQTT connection failure                 | The system shall handle temporary MQTT client connection failures without data corruption     |
| **NFR-22** | Application restart                     | Persisted sensor data shall remain available after application restart                        |
| **NFR-23** | Database failure handling               | Database errors shall be logged and handled without exposing sensitive implementation details |

Where supported by the ESP32 implementation, sensor devices should automatically reconnect to the Watairmosphere backend after temporary network interruptions.

## 4.5 Data Retention

| ID         | Requirement              | Target                                       |
| ---------- | ------------------------ | -------------------------------------------- |
| - | - | -                                       |

The retention mechanism shall not delete data required for auditing, diagnostics, or legal requirements unless explicitly permitted by the applicable data policy.

---

# 5. Hardware and Sensor Specification

The initial sensor configuration is expected to support environmental sensors such as temperature, pressure, and humidity sensors.

| Sensor Type            | Example Model | Measurement Range                     | Units    | Interface           |
| ---------------------- | ------------- | ------------------------------------- | -------- | ------------------- |
| Temperature / Pressure | GY-BM280      | -40–85 °C / 300–1100 hPa              | °C / hPa | I²C or SPI (**TBD**)          |
| Humidity               | DHT11         | 20–80 %RH recommended operating range | %RH      | Single-wire digital (**TBD**) |

> **Note:** The exact electrical interface depends on the selected sensor module and hardware implementation. The DHT11 does not use I²C as its native communication protocol.

The system architecture should abstract hardware-specific communication from the application layer so that additional sensor models can be integrated without major changes to the monitoring system.

ESP32 devices are responsible for interfacing with the physical sensors and publishing the resulting measurements to the Watairmosphere backend using MQTT.

---

# 6. Acceptance Criteria

The following acceptance criteria apply to the current high-priority features.

| Feature                     | ID     | Acceptance Criteria                                                                                                                                                                                                       |
| --------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Create Setup**            | FEA-01 | An Admin can create a setup with a unique name and valid configuration. The operation completes within 3 seconds under normal load.                                                                                       |
| **Configure Sensors**       | FEA-03 | An Admin can create a sensor configuration containing type, model, measurement range, unit, and MQTT topic information. Invalid configurations are rejected with a meaningful validation error.                           |
| **Receive Sensor Readings** | FEA-05 | An authorized ESP32 can connect to the Watairmosphere MQTT broker and publish a valid sensor reading. The backend receives and processes the message successfully. Unauthorized devices or invalid messages are rejected. |
| **Live Data Feed**          | FEA-07 | The dashboard displays newly received sensor readings within 2 seconds under normal operating conditions.                                                                                                                 |
| **Threshold Alerts**        | FEA-08 | The system generates an alert when a configured threshold is exceeded. The alert is generated within 3 seconds of the threshold breach.                                                                                   |
| **Log Sensor Readings**     | FEA-10 | Every successfully processed sensor reading is persisted with sensor ID, setup ID, value, unit, and timestamp. The configured retention policy can be automatically enforced.                                             |

### General Acceptance Conditions

A feature shall be considered complete when:

1. The specified functional behavior is implemented.
2. Input validation is implemented where applicable.
3. Appropriate API responses and error handling are provided.
4. Required authorization rules are enforced.
5. Relevant data is persisted correctly.
6. MQTT communication is tested where applicable.
7. Automated tests cover the core functionality.
8. The feature does not violate the defined non-functional requirements.

---

# 7. Recommendations for Future Improvement

The following improvements are recommended but are not mandatory for the initial release.

## 7.1 Sensor Health Monitoring

The system should track the health of each sensor.

Possible states include:

* Online.
* Offline.
* Unknown.
* Error.

The system should also record the timestamp of the last successfully received reading.

## 7.2 Alert Management

Future versions should provide dedicated alert management functionality, including:

* Alert severity.
* Alert acknowledgement.
* Alert history.
* Configurable notification channels.
* Alert suppression/debouncing to prevent repeated notifications.

## 7.5 MQTT Reliability

Future versions should consider additional MQTT reliability mechanisms such as:

* Quality of Service (QoS) configuration.
* Persistent sessions.
* Last Will and Testament (LWT) messages.
* Automatic device reconnection.
* Message deduplication where required.

---

# 8. Document History

| Version | Date        | Author | Description       |
| ------- | ----------- | ------ | ----------------- |
| 1.0     | August 2026 | System | Initial SRS draft |
