# 🌡️ Watairmosphere

A sensor monitoring system for tracking environmental data (e.g. aquariums, greenhouses, indoor spaces) using ESP32 sensors.

> Private learning project as part of my apprenticeship as a Software Developer (Fachinformatiker Anwendungsentwicklung), 2nd year.

## About the Project

Watairmosphere collects sensor data from ESP32 devices via MQTT, processes and stores it, and exposes it through a REST API and a web dashboard. Users can manage sensor setups, view live readings in real time, and receive alerts when configured thresholds are exceeded.

## Tech Stack

- **Backend:** ASP.NET Core (.NET 10), C#
- **Database:** MySQL
- **Communication:** MQTT (ESP32 → Backend), REST/HTTP (Web Client → Backend)
- **API Docs:** OpenAPI + Scalar
- **Containerization:** Docker
- **Hardware:** ESP32 microcontrollers with environmental sensors (e.g. temperature, humidity, pressure)

## Features

- Manage sensor setups and individual sensors
- Receive and validate sensor data via MQTT
- Real-time dashboard with live readings
- Threshold-based alerts
- Historical data visualization
- REST API with interactive documentation
- JWT-based authentication with role-based access control (Admin/Monitor)

## Status

🚧 Work in progress – this is a private practice/learning project, not a production system.

## Documentation

Full specification available in [`SRS.md`](https://github.com/HKDngIT/Watairmosphere/blob/main/docs/SRS.md).

## License

Private project – no license yet.