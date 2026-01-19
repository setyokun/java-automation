# QA Automation Portfolio – Sauce Demo (Java)

## 📌 Overview
This repository contains an **end-to-end QA automation framework** built using **Java**, covering **API, Web, and Mobile automation** in a single mono-repo structure.

The purpose of this project is to demonstrate how QA automation is designed, structured, and executed in a **real-world environment**, focusing on:
- Maintainability
- Scalability
- Clear test strategy per layer

The application under test is **Sauce Demo**, a widely-used sample e-commerce application in the QA community.

---

## 🎯 Automation Scope

This project covers **three testing layers**, all targeting the same business domain:

### 1️⃣ API Automation
**Objective:**  
Validate backend business logic, data integrity, and error handling.
will use this API: https://jsonplaceholder.typicode.com/ for this project 

**Tools & Tech:**
- Java
- RestAssured
- TestNG
- Maven

**Test Coverage:**
- Authentication (valid & invalid login)
- Product retrieval
- Cart and order-related API validation
- Negative scenarios (invalid payload, unauthorized access)
- Response status code & schema validation

📌 API tests have the **largest coverage**, as backend logic is the foundation of the system.

---

### 2️⃣ Web Automation
**Objective:**  
Validate critical user journeys from an end-user perspective.

**Tools & Tech:**
- Java
- Selenium WebDriver
- TestNG
- Page Object Model (POM)

**Test Coverage:**
- User login
- Product browsing
- Add to cart
- Checkout flow
- Logout

📌 Web automation focuses on **happy path and core user flows**, not exhaustive UI testing.
using this web: https://www.saucedemo.com/ for this project
---

### 3️⃣ Mobile Automation
**Objective:**  
Validate critical functionality on the mobile application.

**Tools & Tech:**
- Java
- Appium
- TestNG
- Android Emulator / Real Device

**Test Coverage:**
- Login functionality
- Product listing
- Basic cart interaction
- Logout

📌 Mobile automation is intentionally scoped to **critical paths**, following real-world testing strategy.
will use sample android apps from https://github.com/saucelabs/sample-app-mobile/releases here
---

## 🔗 Integrated End-to-End Scenario
This project also demonstrates **cross-layer integration testing**:

1. **API Automation**
   - Authenticate user
   - Prepare test data (e.g., product or order)

2. **Web Automation**
   - Login via web
   - Verify data created from API is visible in UI

3. **Mobile Automation**
   - Login via mobile app
   - Verify consistency of data across platforms

This approach reflects how modern QA teams validate **system consistency across channels**.

---

## 🧱 Project Structure
This repository uses a **Maven multi-module (mono-repo) architecture**:

```text
qa-automation-saucedemo/
│
├── api-tests/        # API automation module
├── web-tests/        # Web automation module
├── mobile-tests/     # Mobile automation module
├── shared/           # Shared utilities & configuration
└── pom.xml           # Parent POM
