# Lu Chengmin — Resume

## 1. Personal Information

| Item | Detail |
| --- | --- |
| Name | Lu Chengmin |
| Date of Birth | August 6, 1987 |
| Phone | +86 17780611032 |
| Email | 330385269@qq.com |
| City | Chengdu, China |
| Experience | Entered the workforce in 2008; 18+ years in software R&D and project delivery |
| Education | College Diploma (Associate Degree) |

## 2. Target Roles

- Java Backend Developer / Full-Stack Developer
- Tech Lead / Software Architect
- Domestic Technology Adaptation (Xinchuang) / Localization Specialist
- Project Manager / Delivery Director

## 3. Professional Profile

A versatile engineer with a career starting in 2008, working across four technical domains: **low-code platforms, device IoT platforms, Android smart terminals, and audio/video streaming**. Combines full-stack development, firmware and system build engineering, platform product design, architecture, and delivery management.

Three defining milestones in the career:

1. **Low-code platforms** — From the early scfesco platform to the Shenzhen Metro ISZMC low-code platform, continuously involved in the evolution of low-code products, covering form and workflow modeling, runtime engines, security hardening, and domestic technology adaptation.
2. **Device IoT platforms** — Represented by VeiLinks / IotLinks, covering device protocol integration, video access, time-series data storage, and containerized deployment.
3. **Android smart terminals and firmware** — Extended from application development into the Android system layer: self-developed layer-rendering SDK, firmware compilation and OTA upgrades on mainstream chip platforms, virtual camera, and system signing; led the delivery of a digital-human solution for live-streaming appliances.

Core competencies fall into four areas:

- **Enterprise backend development** — Spring Boot + JPA/QueryDSL stack; strong in complex business modeling, data-access layer design, and dual-database compatibility (Oracle / Dameng).
- **Domestic technology adaptation** — Hands-on deployment and adaptation experience with Xinchuang servers, domestic operating systems, middleware, and databases; handled schema migration and SQL syntax compatibility issues.
- **Device and system-level engineering** — Android Framework and system application development, firmware build on mainstream chip platforms, OTA upgrades, virtual camera, system signing, and multi-channel firmware delivery.
- **Security and delivery governance** — Led field-level national-cryptographic (SM-series) encryption and data masking, SM2 front-end integration, SSO and security framework upgrades; resolved cross-instance cache consistency issues; responsible for performance acceptance and multi-instance deployment.

## 4. Core Skills

| Category | Technologies and Capabilities |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, JPA, QueryDSL, Spring MVC, Hibernate, Shiro, Maven |
| Databases & Storage | Dameng DM8, Oracle, Redis, MySQL / PostgreSQL, IoTDB, TimescaleDB; Oracle-compatible SQL, schema migration |
| Frontend | Vue, JavaScript, uni-app, Flutter |
| Mobile | Native Android, Framework system APIs, WeChat Mini Program |
| Android Firmware | Android source build for Rockchip / Qualcomm platforms, full and incremental OTA packages, virtual camera, camera module tuning, system signing, multi-channel delivery |
| Audio/Video & Digital Human | Self-developed layer-rendering SDK (OpenGL ES / JNI / C++ / NDK), RTMP streaming, speech synthesis and voice cloning, LLM knowledge base, digital-human models and voice interaction |
| Middleware & Xinchuang | Kingdee middleware, Xinchuang ARM servers, domestic operating systems, domestic containers |
| Security | Field-level national-cryptographic encryption and masking, SM2, SSO domain awareness, Spring Security, configuration encryption |
| Workflow & Integration | Warm-Flow workflow engine, OA approval integration, approval lookup and delegation |
| Device Platforms | Device access protocols, GB28181 video access, device models and alarm parsing, map-based location dashboards |
| Tools & Engineering | Git, IDEA, JMeter, nmon, Linux operations and log diagnostics |

## 5. Professional Experience

### 1. Android Live-Streaming Appliance System and Firmware Development

**Role**: Android System & Application Lead (application development + firmware build + delivery)

**Tech Stack**: Android, Rockchip / Qualcomm platforms, OpenGL ES / JNI / C++, RTMP, Java / C++

**Overview**: An Android smart live-streaming terminal for e-commerce and digital-human scenarios, with a complete application portfolio covering the main display, secondary control screen, OTA upgrade service, and showroom demo. Scope extended from upper-layer applications down to system-level firmware build and full-device delivery, supporting multiple hardware platforms and carrier-specific versions.

**Key Contributions**:

- Led the design and development of multiple applications — main display, secondary control screen, OTA upgrade service, and showroom client — delivering layer and asset management, carousel and single playback, overlay backgrounds, teleprompter, scrolling captions, and main/secondary display pairing and unbinding.
- **Self-developed layer-processing SDK (CCSdk)**: Independently designed and built a live-streaming layer-rendering SDK on OpenGL ES + JNI + C++, supporting camera, image, video, text, and external-rendering layers plus picture-in-picture. Integrated mainstream streaming protocols and audio components; delivered as an AAR with bilingual documentation, sample projects, and a licensing mechanism. Also includes companion modules such as a Unity3D camera bridge.
- Integrated third-party image-container SDKs and hidden system APIs for video layer compositing and virtual camera output.
- **Firmware build and system layer**: Built Android system images from source for Rockchip and Qualcomm platforms, produced full and incremental OTA packages; introduced new Framework system APIs and maintained consistency between the system API and upper-layer applications; implemented a virtual camera and completed camera-module tuning and multimedia optimization.
- **Delivery and release management**: Owned system-level signing and multi-version delivery across operating-system ecosystems and carrier channels; defined device coding rules and version matrices to support mass-production channel management.
- **Digital human for live streaming**: Designed and delivered a local-streaming digital-human solution integrating speech synthesis, voice cloning, LLM knowledge base, and digital-human models, with voice-interruption wake-up and conversational interaction.

### 2. Shenzhen Metro ISZMC Low-Code Platform (1.0 / 2.0)

**Role**: Full-Stack Developer / Domestic Technology Adaptation Lead

**Positioning**: A representative low-code platform for Shenzhen Metro, covering the low-code runtime, form and workflow engines, security hardening, and domestic technology adaptation.

**Tech Stack**: Spring Boot, JPA/QueryDSL, Dameng DM8, Redis, Vue, Kingdee middleware, domestic operating systems

**Key Contributions**:

- Developed multiple backend modules on Spring Boot + JPA/QueryDSL + domestic database, supporting the low-code runtime and core business capabilities.
- Deployed Xinchuang server clusters, adapted to domestic operating systems and middleware; implemented multi-instance and proxy architecture, resolving logging configuration and multi-instance coordination issues.
- Led field-level national-cryptographic encryption of sensitive fields covering user and employee information; versions 1.0 and 2.0 share one key system; completed configuration-encryption verification.
- Advanced SSO domain awareness, SM2 front-end integration, and security-framework upgrades.
- Diagnosed field-cache consistency issues in a dual-cache architecture and defined a consistency approach for the problem that cross-instance invalidation only affected the local instance.
- Handled database schema migration, reserved-word conflicts, and compatible-SQL parsing; resolved build timeouts through root-cause analysis, significantly reducing build time and enabling offline builds.
- Owned performance acceptance, meeting concurrency targets using mainstream load-testing and system-sampling tools.

### 3. scfesco Low-Code Platform

**Role**: Core Developer

**Positioning**: An early self-developed low-code platform and the starting point of the subsequent low-code product line.

**Tech Stack**: Spring, Spring MVC, Spring Data JPA, Hibernate, Shiro

**Key Contributions**:

- Built the platform foundation on the Springside skeleton, integrating the data-access layer and transaction management.
- Introduced a security framework for authentication and authorization, and established core platform capabilities with caching and connection pooling.
- Contributed to form / data modeling and runtime capabilities, accumulating core design experience for later platform products.

### 4. VeiLinks / IotLinks Device Management Platform

**Role**: Platform Development & Integration Lead

**Positioning**: A device access and management platform (IoT Management Platform) for device protocol integration, video surveillance, and time-series data management.

**Tech Stack**: Device access protocols, GB28181, time-series databases, domestic containers, Vue

**Key Contributions**:

- Developed multiple platform modules, integrating official device protocols and managing device models.
- Delivered camera video access, platform integration, and gateway deployment and operations; defined video-surveillance integration standards.
- Deployed and integrated time-series databases, establishing time-series data storage capability.
- Validated domestic container solutions and industry-cloud resource provisioning; completed the platform's containerized deployment scheme.
- Implemented map-based device locations and dashboards, integrated elevator-cloud services, and contributed to data-interchange specifications.

### 5. China Mobile IoT Platform (Smart Fire-Safety SaaS)

**Role**: Platform Product Manager / Full-Stack Developer

**Tech Stack**: IoT platform, device access and message processing, device-model parsing

**Key Contributions**:

- Managed product design and development coordination for workflow, application, and fire-safety modules; participated in release testing and launch.
- Integrated a sleep-monitoring band end-to-end, from device access and message processing to business applications, covering device-model definition, data calibration, and alarm-event parsing.
- Resolved alarm enumeration mismatches and platform message-push integration issues; diagnosed and fixed cache-clearing problems.

### 6. Warm-Flow Workflow Engine

**Role**: Workflow Module Developer / Troubleshooting Lead

**Tech Stack**: Warm-Flow workflow engine, Vue, OA approval integration

**Key Contributions**:

- Diagnosed and fixed empty category, to-do, and approval-history pages, along with process search failures.
- Added delegation capability to the workflow UI.
- Fixed a repeated-refresh loop in OA approval integration, mapped the dual-interface flow, and implemented response parsing.

### 7. Yanfei Smart Elder-Care Screen (Android)

**Role**: Android Application Developer

**Tech Stack**: Android, streaming APIs, OTA system signing

**Key Contributions**:

- Iterated on home-screen layout, health trend charts, and reports.
- Implemented AI streaming analysis and aligned back-end interface contracts.
- Researched and delivered an OTA system-signing scheme.

### 8. Other Projects

- **ISZMC Mobile Mini Program** — Extended the platform's mobile capabilities.
- **Government and utility mini programs** — Mini-program, Android, and back-end services.
- **Data tools** — Data-analysis tooling based on a game data API, and configuration-string encoding/decoding.
- **Android applications** — Companion apps for smart hardware and system-level modification research.
- **Cross-platform UI** — Flutter and TDesign framework adoption.

## 6. Education

| Period | Institution | Major | Degree |
| --- | --- | --- | --- |
| Mar 2016 – Jul 2018 | Southwest University of Science and Technology | Computer Application Technology (Adult Higher Education, part-time) | College Diploma (Associate Degree) |
