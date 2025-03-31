# 🏗️ System Architecture – Emma's Wellness Tracker

This page explains the system's high-level architecture using a layered structure. The application is built using a clean separation of concerns to ensure modularity, reusability, and maintainability.

---

## 🧱 Architecture Overview

The system is a **.NET 8 console-based application** structured in three main layers:

---

### 1. **User Interface (UI Layer)**
- Console-based interaction with Emma
- Displays main menu, prompts for input, and shows confirmation or stored logs
- Implemented in: `Program.cs` and `WellnessTracker.cs`

---

### 2. **Application Logic (Service Layer)**
- Processes user input
- Handles orchestration between UI and data layer
- Validates and organizes data before storage
- Implemented in: `WellnessTracker.cs`

---

### 3. **Data Access Layer**
- Manages storage of logs (in-memory and JSON-based file storage)
- Responsible for persisting and loading `WellnessLog` data
- Implemented in: `LogManager.cs`

---

### 4. **Data Model**
- Represents the structure of a wellness log entry
- Implemented in: `WellnessLog.cs`

---

## 📐 Architecture Diagram

![Architecture Diagram](https://github.com/user-attachments/assets/aab7a0c6-a8a5-49b8-9df1-712c80d3581a)

