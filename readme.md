# 📊 Nexus Analytics | Modern Dashboard UI

Nexus Analytics is a zero-dependency, single-page application (SPA) dashboard built to showcase modern UI design, dark mode implementation, and complex dynamic logic using only **Vanilla JavaScript and Tailwind CSS**.

This project provides a full-featured mock analytics environment, complete with user authentication, state management, animated charts, and dynamic data rendering—all within a single `index.html` file.

## ✨ Features

* **Zero Dependency:** Built purely with HTML, Tailwind CSS (via CDN), and Vanilla JavaScript (ES6+).
* **Authentication Flow:** A fully functional mock Login/Sign-up screen with input validation and state toggling.
* **SPA Structure:** Seamless transition between the **Auth View** and the main **Dashboard App** without page reloads.
* **Dark Mode Toggle:** A persistent light/dark mode switch with support for system preferences.
* **Dynamic Dashboard:** Key Performance Indicators (KPIs), animated line charts (using SVG and CSS), and dynamic traffic and transaction tables are rendered via JavaScript.
* **Custom Animations:** Smooth CSS transitions for theme changes, view switching, and data visualization.
* **Responsive Design:** A fully responsive layout with a toggleable mobile sidebar.
* **Modern UI:** Utilizes Tailwind CSS for styling and **Lucide Icons** for a clean, professional aesthetic.

## 🛠️ Tech Stack

* **HTML5:** The base structure of the application.
* **Tailwind CSS:** Used via CDN for rapid, utility-first styling.
* **Vanilla JavaScript (ES6+):** Manages all application state, authentication logic, dynamic data generation, and DOM manipulation.
* **SVG/CSS:** Used for rendering the responsive and animated Revenue Chart.
* **Lucide Icons:** A lightweight, open-source icon library (included via CDN).

## 🚀 Getting Started

Nexus Analytics is designed for simplicity and demonstration. It requires no installation, no build steps, and no server.

### Prerequisites

You only need a modern web browser.

### Installation & Launch

1.  **Clone the repository (or download the `index.html` file):**
    ```bash
    git clone [https://github.com/your-username/nexus-analytics-dashboard.git](https://github.com/your-username/nexus-analytics-dashboard.git)
    cd nexus-analytics-dashboard
    ```
2.  **Run the application:**
    Simply double-click the `index.html` file in your file explorer. It will open directly in your web browser.

### 🔑 Demo Credentials

To quickly access the dashboard, use the built-in demo credentials:

| Field | Value |
| :--- | :--- |
| **Email** | `demo@nexus.com` |
| **Password** | `password123` |

*(Note: You can click the **"DEMO MODE"** link on the login screen to auto-fill these fields.)*

## 💡 Key JavaScript Logic

The `<script>` block contains all the application logic, which is tightly organized:

| Function/Variable | Description |
| :--- | :--- |
| **`state` Object** | Central object managing application state (user data, theme, login mode). |
| **`handleAuth(e)`** | Manages form submission, basic validation, and simulates a 1.5s API delay before login. |
| **`loginUser(userData, animate)`** | Handles the core transition from the Auth View to the Dashboard. |
| **`regenerateData()`** | Called on login/refresh button click. Generates new random data for all KPIs and charts. |
| **`renderChart(data)`** | Responsible for calculating SVG coordinates and dynamically rendering the line chart, including the `chart-path` CSS animation. |
| **`animateValue(id, start, end, prefix)`** | A utility function used to create the smooth, counting animation effect on the KPI numbers. |
| **`toggleTheme()`** | Controls the addition/removal of the `dark` class on the `<html>` element. |

## 🎨 Styling & Design

* **Tailwind Configuration:** Custom colors are defined in `tailwind.config` to match the **primary (`#6366f1`)** and **secondary (`#8b5cf6`)** theme.
* **Glassmorphism:** The header uses a `glass` utility class for a modern, frosted-blur effect.
* **Custom Utilities:** Custom CSS is used for scrollbar styling, the loading spinner, and the SVG path drawing animation (`@keyframes draw`).