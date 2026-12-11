# 🍣 Sushi Rão — Order Monitoring & Automatic Reprint System

> **Software Engineering Project (2026.2)** — Department of Computer Science, Federal Rural University of Rio de Janeiro (UFRRJ – IM)

A **Software Engineering documentation, modeling, test planning, and prototyping repository** for a high-throughput restaurant kitchen order monitoring and automatic ticket reprinting system.

---

## 🎯 Problem & Solution Overview

During peak operating hours (up to ~100 orders/hour), thermal kitchen printers occasionally drop tickets from the queue, leading to delayed deliveries and end-of-day reconciliation discrepancies.

This system solves that operational bottleneck by providing:
- **Sequential Order Tracking:** Unique daily sequential ticket numbering (`RN1`) with automatic gap detection (`RF13`, `RF14`).
- **Real-Time Print Failure Alerts:** Visual and audible alerts within 2 seconds (`RNF2`) whenever a thermal printer fails to confirm a ticket within the 30-second threshold (`RN2`).
- **One-Click Reprint (`2ª VIA`):** Instant ticket reprinting with duplicate-prevention tagging and full audit logging (`RF11`, `RF12`, `RN4`).
- **Role-Based Access Control:** Separate workflows for **Kitchen/Expedition Staff** (queue monitoring, status progression, reprinting) and **Managers** (order cancellation, SLA threshold configuration, end-of-day financial & operational closing reports).

---

## 🗂️ Repository Structure (Organized by Engineering Stage)

```text
Sistema de pedidos/
├── 01-processo-e-ciclo-de-vida/
│   └── etapa-1-processo-e-ciclo-de-vida.pdf               # Incremental lifecycle justification, phases & workflow diagrams
├── 02-requisitos-e-elicitacao/
│   ├── etapa-2-documento-de-requisitos.pdf                # Scope, 17 Functional Req., 8 Business Rules & 7 Non-Functional Req.
│   └── etapa-2-entrevista-gerencia.pdf                    # Semi-structured stakeholder interview with restaurant management
├── 03-casos-de-uso-uml/
│   ├── etapa-3-especificacao-casos-de-uso.docx            # Full specifications for 14 Use Cases (UC01–UC14)
│   └── diagrama-casos-de-uso.png                          # UML Use Case Diagram (Actors, <<include>> & <<extend>>)
├── 04-plano-e-casos-de-teste/
│   └── etapa-4-plano-e-casos-de-teste.pdf                 # Test Plan & 14 Black-Box Test Cases (CT01–CT14)
├── 05-prototipo-baixa-fidelidade/
│   └── etapa-5-prototipo-baixa-fidelidade.pdf             # Low-fidelity interactive wireframe documentation & stakeholder sign-off
├── diagrams/
│   └── diagrama-casos-de-uso.png                          # High-resolution UML diagram preview
└── README.md
```

---

## 🧩 UML Use Case Diagram

<div align="center">
  <img src="./diagrams/diagrama-casos-de-uso.png" width="680" alt="UML Use Case Diagram - Sushi Rão Order Monitoring System" />
</div>

---

## 🛠️ Engineering Artifacts Summary

| Stage | Deliverable | Key Highlights |
| :--- | :--- | :--- |
| **Stage 1** | Software Process & Lifecycle | Incremental lifecycle model divided into Phase 0 (Pre-Project), Phase 1 (Design/Prototype), and Phase 2 (Implementation). |
| **Stage 2** | Requirements Engineering | Brainstorming + Management Interview; **17 Functional Requirements (`RF1–RF17`)**, **8 Business Rules (`RN1–RN8`)**, and **7 Non-Functional Requirements (`RNF1–RNF7`)**. |
| **Stage 3** | UML Modeling & Use Cases | UML Use Case Diagram and detailed main, alternative, and exception flows for **14 Use Cases (`UC01–UC14`)**. |
| **Stage 4** | Verification & Test Plan | Unit, Integration, System, and Alpha Acceptance test strategy with **14 Test Cases (`CT01–CT14`)** using Equivalence Partitioning and Boundary Value Analysis. |
| **Stage 5** | Interactive Wireframe Prototype | Navigable UI prototype built in **Figma** covering login, kitchen queue, failure alerts, `2ª VIA` reprint, SLA settings, and PDF closing report (stakeholder validated). |

---

## 🎨 Interactive Prototype

- **Tool:** Figma (Figma Make)
- **Interactive Link:** [View Low-Fidelity Prototype on Figma](https://www.figma.com/make/bogSy5GYJUFdaJKBLxNF0y/prototipo-de-reimpressao-de-comandas--c%C3%B3pia-?t=PwTiga4K0DghRJsM-1)

---

## 👥 Project Team

- **Beatriz Corleth Araujo**
- **Camily Silva de Araujo**
- **Daniela Santiago Santos**
- **Lucas da Rocha Marcelo**
- **Maria Sofia Batista Pereira**
- **Mariana Aparecida Neves Pavani**
