# Architecture Diagrams

## Level 1 — System Context

This diagram shows how users interact with River Watch and how the system integrates with external services.

```mermaid
flowchart TD

    User[User<br/>Person]

    RiverWatch[River Watch<br/>Software System]

    ANA[ANA<br/>Hydrological Data Provider]
    OpenMeteo[Open-Meteo<br/>Weather and Forecast Provider]
    Google[Google<br/>OAuth2 Identity Provider]
    GitHub[GitHub<br/>OAuth2 Identity Provider]
    Telegram[Telegram<br/>Messaging Platform]

    User -->|Uses monitoring system| RiverWatch

    RiverWatch -->|Fetches hydrological data| ANA
    RiverWatch -->|Fetches weather data and forecasts| OpenMeteo
    RiverWatch -->|Federated authentication| Google
    RiverWatch -->|Federated authentication| GitHub
    RiverWatch -->|Sends notifications| Telegram
```

## Level 2 — Container Diagram

This diagram shows the main containers that compose River Watch, their responsibilities, and how they communicate.

```mermaid
flowchart TD

    User[User<br/>Person]

    subgraph RiverWatch["River Watch"]
        Frontend[Angular SPA<br/>Web Application]
        Backend[Spring Boot API<br/>REST API + Business Logic + Scheduled Jobs]
        Database[(PostgreSQL + PostGIS<br/>Relational Database)]
    end

    ANA[ANA<br/>Hydrological Data Provider]
    OpenMeteo[Open-Meteo<br/>Weather and Forecast Provider]
    Google[Google<br/>OAuth2 Identity Provider]
    GitHub[GitHub<br/>OAuth2 Identity Provider]
    Telegram[Telegram<br/>Messaging Platform]

    User -->|HTTPS| Frontend

    Frontend -->|HTTPS / JSON| Backend

    Backend -->|JDBC / PostgreSQL Wire Protocol| Database

    Backend -->|HTTPS / REST| ANA
    Backend -->|HTTPS / REST| OpenMeteo

    Backend -->|HTTPS / OAuth2| Google
    Backend -->|HTTPS / OAuth2| GitHub

    Backend -->|HTTPS / Telegram Bot API| Telegram
```
