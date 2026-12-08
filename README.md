<div align="center">

<img src="assets/forge.svg" width="100%" alt="CAMP — Forge terminal online" />

# Naphawit Audomsri // CAMP

**Software Development · Applied AI · IoT · Research**

<img src="assets/typing.svg" alt="Animated developer introduction" />

[![GitHub](assets/github.svg)](https://github.com/mrCth)
[![LinkedIn](assets/linkedin.svg)](https://www.linkedin.com/in/naphawit-audomsri-535097262/)
[![Email](assets/email.svg)](mailto:camppubg@gmail.com)

*Knowledge is power. Engineering is practice.*

</div>

## 01 // Identity manifest

```text
> designation : CAMP / mrCth
> affiliation : Rangsit University, Thailand
> discipline  : Software, IoT, applied AI and research
> directive   : Build useful systems across hardware and software
> learning    : AI systems, architecture and DevOps
```

I am a university student and developer interested in connecting software with the physical world. My projects span web applications, embedded systems, environmental computing and local AI. I enjoy designing systems, implementing them and investigating how they behave in practice.

<img src="assets/pulse.svg" width="100%" alt="Animated forge signal" />

## 02 // Research archive

### [CamTreeO2 / ITOE — Individual Tree Oxygen Estimation](https://github.com/mrCth/ITOE-Tree-Oxygen-Estimation)

![Research accepted](assets/research.svg)

A collaborative environmental computing research project focused on estimating oxygen production at the individual-tree level. My contributions include system design, software implementation and some interface design. The research has been accepted; formal publication details will be added when available.

## 03 // Active and archived constructs

| Project | Focus | Status |
| :--- | :--- | :--- |
| **Dewy × Wewy** | Smart irrigation, ESP8266, PHP/MySQL, React/LINE LIFF, automated pump control | Prototype / development |
| **Stardew Living World** | Local AI NPC dialogue, Ollama, per-NPC memory retrieval, SQLite, C# / SMAPI | In development |
| **LINE Beacon Attendance** | ESP32 BLE beacon, LINE webhook, registered-user attendance and visit logs | Prototype |
| **Full-stack CI/CD project** | Next.js, MySQL, Prisma, Docker Compose and Jenkins | Academic project |

<details>
<summary><b>Inspect architecture // Dewy × Wewy</b></summary>

```mermaid
flowchart LR
    S[Soil sensor] --> E[ESP8266]
    E -->|HTTPS telemetry| A[PHP API]
    A <--> D[(MySQL)]
    A -->|Pump decision| E
    E --> P[Relay and pump]
    E --> O[OLED]
    U[React / LINE LIFF] <-->|Settings and readings| A
```

</details>

<details>
<summary><b>Inspect architecture // Stardew Living World</b></summary>

```mermaid
flowchart LR
    N[NPC interaction] --> M[SMAPI mod]
    M <--> R[Per-NPC memory retrieval]
    R <--> D[(SQLite)]
    M <--> L[Local Ollama model]
    M --> V[Response validation and UI]
```

</details>

TARS is also part of my project portfolio; a detailed description will be added once its scope is documented.

## 04 // Tech arsenal

Technologies used across projects and coursework; not a claim of equal proficiency in every tool.

| Domain | Technologies |
| :--- | :--- |
| Languages | <img src="assets/icons/php.svg" width="42" alt="PHP" /> PHP · <img src="assets/icons/javascript.svg" width="42" alt="JavaScript" /> JavaScript · <img src="assets/icons/typescript.svg" width="42" alt="TypeScript" /> TypeScript · <img src="assets/icons/csharp.svg" width="42" alt="C#" /> C# · <img src="assets/icons/cplusplus.svg" width="42" alt="C++" /> C++ |
| Web | <img src="assets/icons/react.svg" width="42" alt="React" /> React · <img src="assets/icons/nextjs.svg" width="42" alt="Next.js" /> Next.js · <img src="assets/icons/html5.svg" width="42" alt="HTML5" /> HTML5 · <img src="assets/icons/css3.svg" width="42" alt="CSS3" /> CSS3 |
| Data | <img src="assets/icons/mysql.svg" width="42" alt="MySQL" /> MySQL · <img src="assets/icons/sqlite.svg" width="42" alt="SQLite" /> SQLite · <img src="assets/icons/prisma.svg" width="42" alt="Prisma" /> Prisma |
| Embedded | <img src="assets/icons/arduino.svg" width="42" alt="Arduino" /> Arduino · ESP32 / ESP8266 |
| DevOps | <img src="assets/icons/docker.svg" width="42" alt="Docker" /> Docker · <img src="assets/icons/jenkins.svg" width="42" alt="Jenkins" /> Jenkins · <img src="assets/icons/git.svg" width="42" alt="Git" /> Git · <img src="assets/icons/vscode.svg" width="42" alt="VS Code" /> VS Code · <img src="assets/icons/postman.svg" width="42" alt="Postman" /> Postman |
| AI experiments | Ollama · Local LLMs · RAG · Persistent NPC memory |
| Integration | LINE LIFF · REST APIs · BLE · Sensors · OLED · CI/CD |


## 05 // Forge telemetry

<div align="center">
<img width="49%" src="assets/stats.svg" alt="GitHub statistics" />
<img width="49%" src="assets/top-langs.svg" alt="Repository language distribution" />
</div>

[View contribution history on GitHub](https://github.com/mrCth)

## 06 // Servo-serpent protocol

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mrCth/mrCth/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mrCth/mrCth/output/snake-light.svg" />
  <img src="https://raw.githubusercontent.com/mrCth/mrCth/output/snake-dark.svg" alt="Animated contribution snake" width="100%" />
</picture>
</div>

## 07 // Establish uplink

- **GitHub:** [@mrCth](https://github.com/mrCth)
- **LinkedIn:** [Naphawit Audomsri](https://www.linkedin.com/in/naphawit-audomsri-535097262/)
- **Email:** [camppubg@gmail.com](mailto:camppubg@gmail.com)

Open to software engineering internships, research collaboration and conversations about IoT and applied AI.

<div align="center">
<img src="assets/pulse.svg" width="100%" alt="Forge signal" />

`while (learning) { build(); test(); improve(); }`

**// END TRANSMISSION — THE FORGE REMAINS ONLINE //**
</div>
