<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg"><img src="docs/hero-light.svg" alt="Smart Parking — a car-park prototype that untangles blocked-in cars"></picture>

</div>

Smart Parking is my final-year project for the Computer Engineering degree, built in the context of Smart ESI. In the university car park, a car in a front bay can block the ones behind it, and today those conflicts are solved by hand: slowly and with no trace. This prototype detects whether each front bay is occupied, lets the driver in front leave a phone number, lets the blocked driver press that bay's button, alerts the registered owner and closes the conflict by itself when the sensor sees the bay free again.

I built the whole project: the backend, the physical model, the kiosk and the deployment. It is a work in progress.

> **This repository is a showcase.** The source code is private, so this page shows what the system does and how it is built. If you would like a walkthrough of the code, get in touch through my [portfolio](https://javifdezalc.dev).

## How it works

Only the six front bays can block anyone, so those are the ones modelled. There are no accounts: the key entity is a **temporary phone registration tied to an occupied bay**.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/bay-states-dark.svg"><img src="docs/bay-states-light.svg" alt="The life of a bay"></picture>

Each bay is mirrored on the physical model by a LED, and each LED shows the same state the backend computes. A blue/white blink means the state is unknown.

<p align="center">
<img src="docs/screens/register.webp" alt="The kiosk: registering a phone on a bay" width="49%">
<img src="docs/screens/ops.webp" alt="The operations panel with component health and KPIs" width="49%">
</p>

The kiosk runs on a tablet served by the Raspberry Pi itself and updates live. The operations panel (with illustrative figures in this capture) shows each component's health and the system's KPIs.

<p align="center">
<img src="docs/screens/model.webp" alt="The physical model of the car park" width="32%">
<img src="docs/screens/wiring.webp" alt="The wiring of the buttons and LED strip" width="32%">
<img src="docs/screens/build.webp" alt="The model being built" width="32%">
</p>

## How it is built

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/hexagonal-dark.svg"><img src="docs/hexagonal-light.svg" alt="Hexagonal architecture"></picture>

| Part | Technology |
| --- | --- |
| Backend | Java 25, Spring Boot 4, Spring Data JPA, Spring Integration MQTT |
| Data | PostgreSQL, Flyway migrations |
| Sensors | Fleximodo occupancy sensors, through ChirpStack and an MQTT broker (Mosquitto) |
| Physical model | Raspberry Pi 4, six buttons on GPIO through Pi4J, a WS2812B LED strip driven by a Python daemon |
| Interfaces | A kiosk for a tablet (live updates over server-sent events) and a password-protected operations panel |
| Tests and delivery | JUnit with Testcontainers, GitHub Actions, deployment to the Pi |

## Decisions worth explaining

### A domain that knows nothing about the outside world
The model and its rules (bays, registrations, conflicts, alerts) depend on no framework: not Spring, JPA, MQTT, GPIO or HTTP. Sensors, buttons, the database, the LEDs and the notification provider are adapters behind ports, which is why the same use cases run against the real hardware, a simulator or a test.

### Sensors speak binary, and repeat themselves
Each reading arrives over MQTT as a binary payload. The backend decodes it, maps the sensor to its bay and drops duplicates using the uplink id, so a message delivered twice changes nothing. Unmapped sensors, unreadable payloads and error flags are discarded.

### A silent sensor is a fault, not a quiet bay
Sensors send keep-alives, so one that has said nothing for too long is marked as broken. Without that, a dead sensor would leave its bay in its last state, identical to a car that has not moved.

### Health has three states, not two
Besides *up* and *down* there is *degraded*: something optional (a LED, a button, a sensor, the broker) has failed and the system keeps working without it. *Down* is reserved for what stops it working, like the database.

### Privacy by design
Phone numbers are stored encrypted with AES-GCM, with a separate HMAC for lookups, are masked in logs and are purged after a while. The system keeps no accounts at all.

### Honest numbers
The KPIs (time to alert, time to resolve and the share of conflicts that resolved themselves) are shown as median and 95th percentile as well as the mean, because a single ignored conflict drags the mean far from what a typical driver experiences.

### Continuous deployment onto the Pi
Every merge to `main` is built and tested on GitHub Actions, and a self-hosted runner on the Raspberry Pi installs it: database backup, version switch, restart and a check that the API responds, with an **automatic rollback** if it does not.

## Where it stands

The sensors, the decoding, the domain, the API, the kiosk, the operations panel, the physical model's buttons and LEDs and the deployment pipeline work. The alert to the owner goes through a port whose adapter is still a stub: connecting a real call or SMS provider is the next step.

## Links

- [Case study on my portfolio](https://javifdezalc.dev/projects/smart-parking)
- [More of my work](https://github.com/JaviFdezAlc)

&copy; 2026 Javier Fernández Alcázar. All rights reserved.
