# Smart IoT Security Locker

**Embedded access control · Event-driven monitoring · Cloud visualization**

A physical locker prototype developed in a university IoT course. It combines RFID-based access control with automatic locking, door-state monitoring, remote supervision and event history. The project addresses a practical limitation of conventional lockers: knowing what happened to the door or access mechanism when the owner is away.

## System design

<img src="architecture.svg" alt="Four-layer architecture from the ESP8266 to the local application and cloud dashboard." width="840">

The controller handles card recognition, door sensing, lock actuation and audible feedback at the device. MQTT carries device status, event messages and remote commands to and from a Python service. The application connects to Telegram and uses a laptop webcam to capture images when an alert occurs or a user requests one.

The revised application also includes a bridge that forwards device status and events to ThingsBoard via HTTPS. The dashboard provides historical views of uploaded telemetry, including supplementary demonstration records. Local access decisions are designed to remain on the controller when remote services are unavailable.

## Engineering approach

| Design decision | Purpose |
| --- | --- |
| Separate the embedded and application layers | Keep device-level decisions independent of the dashboard and notification service. |
| Use door-state feedback for automatic locking | Coordinate the door and lock mechanism instead of actuating blindly. |
| Publish events through MQTT | Separate device state, access events and application-layer communication. |
| Combine alerts with visual context | Give the operator additional information through Telegram and webcam capture when connected. |
| Store telemetry separately | Support retrospective review through a cloud dashboard. |

## Contribution and validation

As a member of the project team, I contributed to the course project and the final technical documentation, including review of consistency across the report, presentation and source material.

The team evaluated valid and invalid RFID access, automatic locking after door closure, unexpected door-opening events, remote status and control, image capture and ThingsBoard visualization. These were prototype-level functional scenarios, not production-scale reliability or security evaluations. A remote reset command was transmitted, but a completed device reboot was not independently verified. Cloud visualization was confirmed using uploaded data; the revised bridge implements automatic forwarding, while the historical demonstration evidence does not establish an independent end-to-end measurement of that path. The stand-alone cloud bridge also passed seven offline unit tests using simulated HTTP responses and temporary local queues; this does not verify live hardware or cloud integration.

## Technology

| Component | Technologies |
| --- | --- |
| Languages | Python, MicroPython, C++ (Arduino) |
| Embedded hardware | Wemos D1 R1 (ESP8266), RC522 RFID, reed switch, servo, buzzer |
| Communication | Wi-Fi, MQTT, HTTPS |
| Application | Python service, Telegram Bot API, webcam |
| Cloud visualization | ThingsBoard |

## Prototype and demonstration

<p align="center"><img src="prototype.jpg" alt="Front panel of the assembled physical locker prototype" width="430"></p>

Physical locker developed for the course demonstration.

<img src="dashboard-charts.png" alt="Cropped ThingsBoard door/lock history and event/security-alert charts." width="800">

ThingsBoard history and event charts from the project demonstration (cropped to show the visualization only).
