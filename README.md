# STW — Secure Transit Women

**Women-only Mobility-as-a-Service (MaaS) platform powered by offline edge biometrics, female-led operations, and privacy-by-design architecture.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.2.0-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.9.0-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

---

## The Idea

Every day, millions of women face harassment and safety risks during their daily commute on public transportation. **STW (Secure Transit Women)** was conceived to solve this problem through a dedicated, subscription-based urban transit model exclusively for women.

Rather than waiting years for traditional public transit concessions, STW is designed as a **smart private/corporate charter network** connecting residential neighborhoods to commercial districts and universities during peak hours.

### Core Operational Pillars
* **Exclusive Access Control:** Only verified women with active subscriptions can board, enforced through automated turnstile biometrics.
* **100% Female Operations:** Vehicles are operated by female drivers and supported by trained female onboard safety monitors, creating safer commutes while generating employment opportunities for women.
* **Sustainable Business Model:** Combines predictable recurring passenger subscriptions with an integrated ecosystem of brand sponsors and mobility partners.

---

## Technical Architecture & Key Features

Public transit systems operate under strict real-world constraints: vehicles pass through tunnels with no cellular signal, and peak-hour boarding cannot afford multi-second cloud latency. STW addresses these constraints with an **edge-first architecture**:

* **1. Onboarding & KYC (Know Your Customer)**
  * Passengers register via the web portal by submitting official ID documents (RG/CNH) and completing a facial liveness check before their first ride.
* **2. Offline Edge Biometrics (~200–400 ms)**
  * Instead of querying a cloud server at every boarding, the bus turnstile terminal caches encrypted facial embeddings of active subscribers locally.
  * Facial recognition runs offline on the edge device, validating identity and unlocking the turnstile in milliseconds—even in 4G/5G dead zones.
* **3. Privacy by Design (LGPD / GDPR)**
  * Raw facial photographs are never stored on vehicle hardware. Only encrypted mathematical vectors (embeddings) are synced to the edge cache, separated from personally identifiable information (PII).
* **4. Dynamic QR Code Contingency**
  * If poor lighting or camera obstruction prevents facial recognition, passengers can board using a time-based dynamic QR code in the app that refreshes every 30 seconds to prevent screenshot sharing.
* **5. Telemetry & Security Alerts**
  * Boarding events are queued locally and synchronized with the central backend whenever connectivity is available. Unauthorized access attempts trigger immediate discreet alerts for the driver and onboard safety monitor.

---

## Tech Stack

| Layer | Technology | Role in the MVP |
| :--- | :--- | :--- |
| **Language & Runtime** | Java 21 | Core backend and edge simulation logic |
| **Framework** | Spring Boot 4.2.0 | REST APIs, dependency injection, and scheduling |
| **Persistence** | Spring Data JPA + MySQL | Central storage for passengers, subscriptions, and boarding logs |
| **Computer Vision** | OpenPnP OpenCV (`4.9.0-0`) | Webcam capture and real-time face detection |
| **Biometric Matching** | Deep Java Library (DJL) | Facial vector (embedding) extraction and cosine similarity comparison |
| **Contingency Access** | Google ZXing (`3.5.3`) | Generation and validation of 30-second expiring QR codes |
| **Frontend (MVP)** | Thymeleaf + HTML/CSS | Passenger onboarding portal and turnstile status monitor |
| **Build & Tooling** | Maven, Lombok, Validation | Dependency management, boilerplate reduction, and input validation |

---

## Project Structure

The MVP is organized as a modular monolith inside `br.com.fernandoperuchi.mvp` to clearly separate cloud responsibilities from onboard edge hardware:

```text
src/main/java/br/com/fernandoperuchi/mvp
├── core          # Domain entities (Passenger, Subscription, BoardingLog), repositories, and business rules
├── biometrics    # Webcam frame capture, face detection, and cosine similarity matching
├── edge          # Offline turnstile simulator, local cache sync, and access decision engine
└── web           # REST controllers, Thymeleaf onboarding views, and dynamic QR endpoints
