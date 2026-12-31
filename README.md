# keemah-web-platform-showcase
The purpose of Keemah is to standardize construction cost planning and deliver accurate, market-aligned cost data across the GCC region. By incorporating real-time project data and continuously updated benchmarks, Keemah enhances accuracy, transparency, inclusiveness, and efficiency throughout the entire estimation lifecycle.
# Keemah – Construction Cost Intelligence & Estimation Platform

**A Unified Web & Mobile Platform for Construction Cost Planning Across the GCC Region**

Keemah is a construction cost intelligence and estimation platform developed by **[Cost Umbrella](https://costumbrella.com)** to standardize construction cost planning and provide accurate, market-aligned cost data across the GCC region.

The ecosystem consists of a centralized **Web Admin Panel** and cross-platform **iOS & Android Mobile Application**, connected through a shared Node.js backend and MongoDB database.

It enables administrators to manage cost benchmarks, construction data, users, projects, subscriptions, and platform operations while providing mobile users with access to construction cost estimation and analytics.

> **Source Code Notice:** This project is maintained in a private GitHub repository to protect proprietary cost benchmarks, estimation algorithms, business logic, and intellectual property.

> **Request Repository Access:** Email [waqaasahmed2345@gmail.com](mailto:waqaasahmed2345@gmail.com?subject=Code%20Access%20Request%20-%20Keemah) with your GitHub username and company/purpose.

---

## Platform Overview

Keemah provides an integrated digital environment for construction cost management and estimation across:

- Saudi Arabia
- United Arab Emirates
- Qatar
- Kuwait
- Bahrain
- Oman

### Platform Architecture

| Platform | Purpose |
|---|---|
| Web Admin Panel | Centralized administration and data management |
| Mobile Application | Construction cost estimation and analytics |
| Backend API | Shared business logic and API services |
| MongoDB | Centralized application database |

---

## Web Admin Panel

The web administration platform provides centralized control over Keemah's operational data, construction cost information, and application management.
[![Keemah Application](https://res.cloudinary.com/kxv0awxe/image/upload/f_auto,q_auto/keemah-websitee)](https://keemah.costumbrella.com)

### Admin Dashboard

Centralized dashboard for monitoring platform activities, operational statistics, and important business information.

**Suggested screenshot:** `https://res.cloudinary.com/kxv0awxe/image/upload/v1798705030/keemah-admin.png`

### Core Administrative Modules

| Module | Description |
|---|---|
| Dashboard | Platform overview and analytics |
| User Management | Manage registered users and accounts |
| Project Management | Manage construction project information |
| Cost Database | Maintain construction cost benchmarks |
| Material Rates | Manage and update material pricing |
| Labour & Equipment | Manage labour and equipment cost data |
| Asset Management | Organize construction asset categories |
| Subscription Management | Manage subscription plans and access |
| Payment Management | Monitor payment records and transactions |
| Reports & Analytics | Review operational and cost-related reports |

*Module descriptions should reflect the features implemented in the actual application.*

### GCC Construction Cost Intelligence

The platform is designed to support structured construction cost information across GCC markets, enabling the management of regional benchmarks and market-aligned estimation data.

---

## Mobile Application – iOS & Android

The Keemah mobile application extends the platform's estimation capabilities to mobile users.

**Application Walkthrough:**

[![Keemah Mobile Application Demo](https://img.youtube.com/vi/muqB027aTL8/maxresdefault.jpg)](https://www.youtube.com/watch?v=muqB027aTL8)

**Key Features:**

- Element-driven estimation using NRM1 RICS and CSI MasterFormat.
- 165+ asset types and 15+ asset classes.
- Instant Rough Order of Magnitude (ROM) calculator.
- GCC country and city-based cost benchmarks.
- Interactive manhour histograms.
- Project cashflow forecasts.
- Quarterly material rate analytics.
- PDF and Excel estimate exports.
- Multi-language support.
- Integrated subscription and payment flows.

---

## Shared Backend & System Architecture

Both the Web Admin Panel and Mobile Application communicate with a shared backend infrastructure.

```text
              KEEMAH ECOSYSTEM
                     |
          -----------------------
          |                     |
     WEB ADMIN PANEL       MOBILE APP
       (React.js)        (React Native)
          |                     |
          ----------- -----------
                     |
                REST APIs
                     |
             NODE.JS / EXPRESS
                     |
          -----------------------
          |                     |
       BUSINESS LOGIC       AUTHENTICATION
          |                     |
          -----------------------
                     |
                  MONGODB
                     |
          CENTRALIZED DATA
```

This architecture provides centralized data management and allows both platforms to work with a common source of application data.

---

## Technology Stack

### Web & Backend

- Frontend: React.js
- Backend: Node.js
- API Framework: Express.js
- Database: MongoDB
- API Communication: REST APIs

### Mobile Application

- React Native CLI
- TypeScript & JavaScript
- Redux Toolkit
- React Navigation
- React Native Reanimated
- Axios
- Async Storage
- i18next

### Integrations & Services

- Apple In-App Purchases
- Stripe
- Razorpay
- Cloudinary

---

## Live Platform & Demonstration

| Resource | Link |
|---|---|
| Live Web Platform | [keemah.costumbrella.com](https://keemah.costumbrella.com) |
| Mobile Application Demo | [Watch on YouTube](https://www.youtube.com/watch?v=muqB027aTL8) |
| Company Website | [Cost Umbrella](https://costumbrella.com) |
| Developer GitHub | [waqaasahmed2345-art](https://github.com/waqaasahmed2345-art) |


## Project Highlights

- Integrated web and mobile application ecosystem.
- Centralized construction cost database.
- GCC-focused construction cost intelligence.
- Structured estimation aligned with international standards.
- Shared backend and database infrastructure.
- Interactive analytics and reporting capabilities.
- Scalable architecture for construction cost management.

---

## Contact & Portfolio

**Developer:** Waqas Ahmed

**GitHub:** https://github.com/waqaasahmed2345-art

**Email:** waqaasahmed2345@gmail.com

**Company:** [Cost Umbrella](https://costumbrella.com)

---

*Keemah – Making Construction Cost Planning Smarter, More Transparent, and More Efficient.*
