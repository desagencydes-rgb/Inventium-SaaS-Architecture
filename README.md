# Inventium: Scalable SaaS Inventory Platform

![React](https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react)
![Firebase](https://img.shields.io/badge/Hosting-Google%20Firebase-orange?style=for-the-badge&logo=firebase)
![Status](https://img.shields.io/badge/Status-Live%20Production-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

**Inventium** is a modern SaaS solution designed for real-time inventory tracking and supply chain analytics. Built on a serverless architecture, it delivers <100ms load times and supports multi-tenant data isolation.

<p align="center">
  <img width="1871" height="930" alt="image" src="https://github.com/user-attachments/assets/c7243030-921d-4f80-8de7-19f22f7e736b" />
</p>

> **🚀 Live Demo:** [Launch App](https://inventium.web.app)
> *Click "Preview Demo Mode" on the login screen to instantly access the admin dashboard.*

## 🏗 High-Level Architecture

The platform utilizes a **Serverless** architecture to minimize infrastructure costs while maximizing scalability.

* **Frontend:** **React 18** with **Next.js** patterns for component modularity.
* **Backend & Auth:** **Google Firebase** (Auth & Firestore) for real-time data syncing and secure identity management.
* **State Management:** **Context API / Redux** for predictable state transitions.

## 🚀 Key Technical Features

### 1. Real-Time Data Sync
* Leveraged **Firestore Listeners** to push stock updates instantly to all connected clients without page reloads (WebSocket-like behavior).
* Implemented optimistic UI updates to ensure interface responsiveness even on slow networks.

### 2. Multi-Tenancy & Security
* **Role-Based Access Control (RBAC):** Custom security rules to distinguish between Admin, Manager, and Staff permissions.
* **Secure Auth:** Integrated Firebase Authentication for strictly typed session management.

### 3. Analytics Dashboard
* Interactive charts utilizing **Chart.js/Recharts** to visualize stock trends, burn rates, and low-stock alerts.
* Automated trigger system for "Critical Level" inventory notifications.

## 🛠 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React.js, TailwindCSS |
| **Backend** | Firebase (Firestore, Auth, Functions) |
| **Hosting** | Google Cloud (Firebase Hosting) |
| **CI/CD** | GitHub Actions (Auto-deploy on merge) |

## 🔒 License & Usage
**© 2026 D.E.S Agency R&D. All Rights Reserved.**

This source code is **Proprietary**. It is published here for **technical review purposes only**.
* Unauthorized copying, modification, distribution, or use of this software is strictly prohibited.
* This codebase is protected by intellectual property laws.
