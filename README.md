# 🎭 Playwright Automation Framework: Conduit Project

<div align="left">
  <a href="https://github.com/christinekim8/playwright-conduit-framework/actions/workflows/playwright.yml">
    <img src="https://github.com/christinekim8/playwright-conduit-framework/actions/workflows/playwright.yml/badge.svg" height="20">
  </a>
  <a href="https://christinekim8.github.io/playwright-conduit-framework/">
    <img src="https://img.shields.io/badge/Allure%20Report-Live-green?logo=allure" height="20">
  </a>
</div>

## 👤 QA Lead's Strategic Overview
As a **QA Lead with 9 years of experience** in leading quality initiatives and defining testing strategies, I engineered this framework to demonstrate a professional-grade automation ecosystem.

In an environment without formal PRDs, I leveraged my expertise in **Requirement Analysis** and **Exploratory Testing** to reverse-engineer business logic and establish a **Shift-Left** quality process. This project is not just a coding exercise; it is a demonstration of how a senior leader orchestrates technology, AI, and process to deliver business value.

---
## 🎯 Test Target
* **Application**: RealWorld Conduit App (Bondar Academy)
* **URL**: [https://conduit.bondaracademy.com/](https://conduit.bondaracademy.com/)
* **Description**: A production-ready social blogging platform (Medium.com clone) used to demonstrate advanced E2E automation patterns.

---

## 🏗️ Strategic Quality Leadership (9+ Years Expertise)
This framework is built upon nearly a decade of SDLC leadership, focusing on high-ROI automation and sustainable architecture.

* **Deep Requirement Analysis:** Analyzed the 'Conduit' application to identify high-risk business flows, ensuring the automation suite covers critical paths (Auth, Editor, Feed) with maximum efficiency.

* **Test Planning Mastery:** Designed a comprehensive Test Scenario Matrix that prioritizes automation based on criticality and technical complexity, rather than random coverage.

* **Architectural Governance:** Applied proven design patterns (POM, Custom Fixtures, Global Setup) refined over 9 years to ensure the code remains maintainable and scalable for large-scale enterprise environments.

---

## 🤖 Strategic AI Collaboration: Human-in-the-Loop
I treat AI as a "Strategic Peer" to accelerate analysis, test design, scripting, and code review while retaining **100% architectural ownership** and quality governance.

**1. Requirement Analysis & Test Strategy**
- **Role:** Acting as a high-reasoning partner for requirement/code analysis and top-down test structuring.
- **Execution:** Leveraged **Claude Code** to analyze application requirements and source behavior, generate functional test scenarios, and map them across the **Test Pyramid** (Unit, API Component, UI Component, and End-to-End).
- **Leadership:** I manually audited and refined every AI-generated scenario to align with real-world business risks, risk priority, and pyramid boundaries.

**2. Tactical Execution & AI-Assisted Code Review**
- **Role:** Real-time pair programmer and structured code reviewer for development velocity and maintainability.
- **Execution:** Used **Claude Code** to accelerate TypeScript scripting, POM implementation, and code reviews guided by **Playwright best practices**.
- **Leadership:** Every line of code underwent my review. I personally directed all refactoring paths and refined asynchronous wait strategies to ensure zero flakiness.

> **Human-in-the-Loop Governance:** To verify that the core architecture, test pyramid strategy, and Playwright implementation reflect my personal engineering judgment, I maintain final control over design and quality decisions. This framework serves as a **"Verified Human-led"** project, showcasing my ability to govern AI tools without losing deep technical mastery.

---

## 📈 Quality Management Workflow

### 1. Test Analysis & Planning (AI-Augmented & Test Pyramid Strategy)
Before writing automation scripts, I used **Claude Code** to analyze application requirements to derive comprehensive functional test scenarios. I then structured these scenarios across the **Test Pyramid** (Unit, API Component, UI Component, and End-to-End) and prioritized critical **End-to-End scenarios** for this Playwright automation suite.
- 📊 [**View Google Sheets: Test Scenario Matrix**](https://docs.google.com/spreadsheets/d/1ZkSBPep7vtqimvpTUn90P5xdxXk1J76SkOOm3wOl5M8/edit?usp=sharing)
  - *Includes: Module-based scenarios, Acceptance Criteria, Test Pyramid classification, and Automation Priority.*


### 2. Project Orchestration (Kanban)
Managed the entire development lifecycle using a structured Kanban board to track tasks, priorities, and sprint progress.
* 📋 **[View Notion: Project Kanban Board]**(https://minkyung-christine.notion.site/Playwright-Automation-Project-2fa921a38d4b8082b39fd90228cdfe35?source=copy_link)

---

## 🏗️ Technical Architecture & Key Features

### 🚀 Engineering Excellence
* **Hybrid Testing Strategy (API + UI):** Implemented high-speed data seeding via API to bypass redundant UI flows, optimizing execution time while maintaining 100% reliability.
* **Page Object Model (POM):** Architected a scalable and maintainable POM structure to minimize maintenance overhead.
* **Data Factory & Management:** Utilized dynamic data generation with `@faker-js` to ensure zero data collisions during parallel execution.
* **Infrastructure & CI/CD:** Integrated **GitHub Actions** with a Playwright-version-matched Docker image for automated regression on every push, with real-time **Allure Reporting** hosted on GitHub Pages.
* **Resilience & Stability:** Advanced error handling, network mocking for edge-case validation, and race-condition mitigation.

---

## 📂 Project Structure
```text
.
├── .github/workflows/     # CI/CD Orchestration (GitHub Actions)
├── src/
│   ├── fixtures/          # Custom fixtures for POM injection (pom.ts)
│   ├── helpers/           # API Helpers for Hybrid Seeding (ApiHelper.ts)
│   ├── pages/             # Page Object Models (POM)
│   ├── types/             # TypeScript Interface definitions
│   └── utils/             # Global Setup & Utilities (global-setup.ts)
├── tests/                 # Feature-based Automated Test Suites
├── allure-results/        # Raw execution data for Allure
├── playwright.config.ts   # Global Framework & Environment Config
├── tsconfig.json          # TypeScript Configuration
└── package.json           # Project Dependencies & Custom Scripts
```
---

## 🏁 Getting Started

To get a local copy up and running, follow these steps:

### 1. Installation
```bash
# Clone the repository and navigate to the project directory:
git clone https://github.com/christinekim8/playwright-conduit-framework.git
cd playwright-conduit-framework

# Copy the example environment file and add your Conduit account credentials.
# PowerShell:
Copy-Item .env.example .env
# macOS/Linux:
cp .env.example .env
```

Edit `.env` and replace `USER_EMAIL` and `USER_PASSWORD` with valid account credentials. The `.env` file is ignored by Git and must not be committed.

### 2. Run tests with Docker
Docker Desktop (including Docker Compose) is the only local prerequisite. The first run builds the Playwright image and installs npm dependencies inside it; no local Node.js, npm packages, or browser installation is needed.
```bash
# Run all tests in Chromium, Firefox, and WebKit
docker compose run --build --rm playwright

# Run only Chromium tests
docker compose run --build --rm playwright npm run test:chromium
```

Test results and reports are written to `test-results/`, `playwright-report/`, and `allure-results/` on the host.

To target another application environment, update `APP_URL` and `API_URL` in `.env`.

### 3. Type-check and view the HTML report
```bash
# Type-check inside the container
docker compose run --build --rm playwright npm run typecheck

# Serve the report at http://localhost:9323
docker compose run --build --rm --service-ports playwright npm run report -- --host 0.0.0.0
```
---

## ✍️ Contact & Author
### Minkyung (Christine) Kim - QA Lead / Senior Quality Engineer
#### LinkedIn: https://www.linkedin.com/in/testninja/
#### GitHub: https://github.com/christinekim8
