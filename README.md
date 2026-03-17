# 🦖 Dinokit

Dinokit is a lightweight productivity web application designed to centralise common student tools - including a focus timer, task manager, and grade calculator - into a single, cohesive interface.

The project focuses on combining functionality with user experience, aiming to make productivity tools feel simple, responsive, and slightly more engaging through a playful UI.

---

## 💡 Project Overview

This project was built to explore how small, everyday tools can be integrated into a single application without adding unnecessary complexity.

Key goals:

* Reduce friction between different productivity tools
* Maintain a clean, intuitive interface
* Build everything using core web technologies 

The result is a multi-page web app that prioritises usability and responsiveness while keeping the implementation straightforward.

---

## ⚙️ Features

### ⏱️ Focus Timer

A Pomodoro-style countdown timer designed for structured study sessions.

* 25-minute countdown with real-time updates
* Start / reset state handling using JavaScript intervals
* Clear visual feedback for session progress

---

### 📝 Task Management

An interactive to-do list for tracking short-term tasks.

* Dynamic task creation and deletion
* Toggle completion state with visual feedback
* DOM manipulation for real-time updates without page reloads

---

### 📊 Grade Calculator

A weighted average mark (WAM) calculator.

* Accepts course name, credit weighting, and grade
* Computes weighted averages dynamically
* Renders results in a structured table

---

### 🎨 UI Customisation

A visual customisation interface for the application’s mascot.

* Allows users to select different accessories
* Demonstrates separation of UI assets and layout
* Adds a layer of engagement without affecting core logic

---

### 🏠 Multi-Page Navigation

A consistent navigation system across all pages.

* Shared navigation bar for routing between features
* Consistent styling and layout across pages
* Modular separation of functionality into individual pages

---

## 🛠️ Technical Implementation

* **Frontend:** HTML, CSS, JavaScript
* **Architecture:** Multi-page static site
* **State Handling:** Managed client-side using JavaScript arrays and DOM updates
* **Styling:** Custom CSS with emphasis on layout consistency and visual hierarchy

Notably, the project avoids external libraries to demonstrate strong fundamentals in:

* DOM manipulation
* Event handling
* State management without frameworks

---

## 🚀 Running the Project

Open the main entry point in a browser:

```bash
home.html
```

No build tools or dependencies required.

---

## 🧠 Key Takeaways

* Designed and implemented a complete multi-feature web application from scratch
* Practised structuring front-end projects without relying on frameworks
* Developed interactive components using pure JavaScript
* Focused on balancing usability, simplicity, and visual design

---

## 📌 Future Improvements

* Persist data using localStorage or a backend
* Convert to a single-page application (SPA)
* Add user accounts and session tracking
* Improve customisation with real-time preview updates
