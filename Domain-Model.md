# 🧬 Domain Model – Emma's Wellness Tracker

This domain model outlines the key entities (classes) in the system and their relationships. The goal is to represent the structure of data used throughout the application.

---

## 🧩 Core Entities

### 1. `WellnessLog`
Represents a single daily entry Emma logs.

**Attributes:**
- `DateTime Date`
- `string Mood`
- `string SleepHours`
- `string Activities`
- `string Food`
- `string Weather`

---

### 2. `LogManager`
Handles storing and retrieving logs from persistent storage (e.g., JSON file).

**Responsibilities:**
- Save logs to a file
- Load logs from a file
- Return all logs to the system

---

### 3. `WellnessTracker`
Service layer that handles input/output between the user and the `LogManager`.

**Responsibilities:**
- Collect input from console
- Create `WellnessLog` instances
- Display entries to user
- Validate basic user input

---

## 🧱 Class Relationships

- `WellnessTracker` uses `LogManager`
- `LogManager` manages a collection of `WellnessLog` instances


![DomainModel](https://github.com/user-attachments/assets/4a67702c-4432-44d8-a8dd-1a611ff53cc3)
