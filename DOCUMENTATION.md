# Campus Feedback System — Project Documentation

A desktop application (Java Swing GUI with a console fallback) that lets students rate and review campus **events**, **courses** and **facilities**, and lets administrators browse, filter and analyze that feedback. Built with core Java only — no external libraries, build tools or database.

> Software Engineering mini-project / OOP Lab Record
> Team: Gokkul K S, Mithun Shanjai C R, Jaichand K J

---

## Table of Contents

1. [Overview](#1-overview)
2. [Features](#2-features)
3. [Requirements](#3-requirements)
4. [Getting Started](#4-getting-started)
5. [Using the Application](#5-using-the-application)
6. [Business Rules & Validation](#6-business-rules--validation)
7. [Architecture](#7-architecture)
8. [Package & Class Reference](#8-package--class-reference)
9. [Data Storage](#9-data-storage)
10. [Predefined Feedback Targets](#10-predefined-feedback-targets)
11. [Exception Handling](#11-exception-handling)
12. [Concurrency (Auto-Save)](#12-concurrency-auto-save)
13. [OOP Concepts Demonstrated](#13-oop-concepts-demonstrated)
14. [Project Structure](#14-project-structure)
15. [Known Limitations & Future Work](#15-known-limitations--future-work)
16. [Further Documentation](#16-further-documentation)

---

## 1. Overview

The system has two roles:

| Role | Capabilities |
|------|--------------|
| **Student** | Sign up, log in, submit a 1–5 star rating with a comment for any predefined target, view personal feedback history (newest first). |
| **Admin** | Log in, view all feedback, search and filter by category, view KPI cards and an analytical report (averages, per-target breakdown, highest/lowest rated). |

The app launches a Swing GUI by default. If the `--cli` flag is passed, or the JVM is running headless (no display), it falls back to a text menu with the same functionality.

## 2. Features

- **Swing GUI** — single-window dashboard with sidebar navigation, card layouts, a sortable `JTable` with colour-coded category badges, and an interactive 5-star rating selector.
- **Live form feedback** — placeholder text, focus highlighting, and a real-time character counter on the comment box.
- **Vector icons** — all icons are drawn with Java2D (`IconFactory`), so there is no dependency on emoji fonts.
- **Console mode** — full menu-driven CLI (`--cli`).
- **Role-based access** — separate Student and Admin portals.
- **Duplicate-review protection** — a student cannot review the same target twice within 24 hours.
- **Analytics** — total count, campus-wide average, per-target statistics, top and lowest rated targets.
- **CSV persistence** — RFC 4180-style escaping, auto-created `data/` folder and files.
- **Background auto-save** — daemon thread flushes data to disk every 30 seconds; data is also saved on exit.

## 3. Requirements

- **JDK 17 or later** (tested up to JDK 25)
- A display for the GUI (not needed for `--cli`)

Check your installation:

```bash
javac -version
java -version
```

## 4. Getting Started

### 4.1 One-click scripts

| Platform | Command |
|----------|---------|
| Windows | Double-click `build_and_run.bat` |
| Linux / macOS | `chmod +x build_and_run.sh && ./build_and_run.sh` |

### 4.2 Manual build

Run from the project root.

**Linux / macOS / Git Bash**
```bash
mkdir -p bin
javac -d bin $(find src -name "*.java")
```

**Windows PowerShell**
```powershell
javac -d bin (Get-ChildItem -Recurse -Filter *.java src | Select-Object -ExpandProperty FullName)
```

**Windows CMD**
```cmd
if not exist bin mkdir bin
javac -d bin src/exception/*.java src/model/*.java src/storage/*.java src/service/*.java src/util/*.java src/ui/*.java src/main/*.java
```

### 4.3 Run

```bash
# GUI (default)
java -cp bin main.Main

# Console mode
java -cp bin main.Main --cli        # "--console" is also accepted
```

> The app reads and writes `data/` relative to the **current working directory**, so always launch it from the project root.

### 4.4 Default credentials

| Role | Username | Password |
|------|----------|----------|
| Admin (auto-created on first launch) | `admin` | `admin123` |
| Student | Create via **Sign Up** (GUI) or menu option **2** (CLI) | — |

## 5. Using the Application

### Student workflow

1. **Sign up** with a username, password, full name and roll number.
2. **Log in** and open the student dashboard.
3. **Submit feedback:** choose a category (Event / Course / Facility) → choose a target → pick 1–5 stars → write a comment → submit.
4. **View history** to see your previous submissions, newest first.

### Admin workflow

1. **Log in** with the admin account.
2. **View all feedback** — use the search box (matches student, target or comment text) or the category filter.
3. **Review KPIs / report** — total feedback, campus average, top-rated and lowest-rated targets, plus a per-target breakdown.

### Console menu overview

```
Main Menu                         Student Menu               Admin Menu
1. Student Login                  Submit feedback            View all feedback
2. Student Registration           View my history            Filter by category
3. Admin Login                    Logout                     View analytical report
4. Exit                                                      Logout
```

A recorded console session is available in [`docs/sample_output.md`](docs/sample_output.md).

## 6. Business Rules & Validation

All constants live in `util.Validator`.

| Rule | Value |
|------|-------|
| Username | ≥ 3 characters; may not contain `,` or `"` |
| Password | ≥ 6 characters; may not contain `,` |
| Full name / roll number | Must not be blank |
| Usernames | Case-insensitive and unique |
| Rating | Integer 1–5 |
| Comment | 5–300 characters (after trimming) |
| Duplicate feedback | Same student + same target within **24 hours** is rejected, with the hours remaining reported |

## 7. Architecture

The project follows a layered **Model – Service – Storage – UI** structure with package-level separation of concerns.

```
┌─────────────────────────────────────────────┐
│  UI layer       ui.*  /  main.Main (CLI)    │  Swing views, console menus
├─────────────────────────────────────────────┤
│  Service layer  service.*                   │  Auth, feedback rules, reports,
│                                             │  auto-save
├─────────────────────────────────────────────┤
│  Storage layer  storage.*                   │  Storage<T> interface + CSV impls
├─────────────────────────────────────────────┤
│  Model layer    model.*                     │  User/Student/Admin,
│                                             │  FeedbackTarget/Event/Course/Facility,
│                                             │  Feedback
└─────────────────────────────────────────────┘
        Cross-cutting: exception.*, util.*
```

**Startup sequence (`main.Main`)**

1. Create `UserFileStorage("data/users.csv")` and `FeedbackFileStorage("data/feedback.csv")`.
2. Create `AuthService`, `FeedbackService`, `ReportService` (services depend on the `Storage<T>` *interface*).
3. Start `AutoSaveService` (30-second interval).
4. Launch the GUI on the Event Dispatch Thread, or run the console loop if `--cli` / headless.

A full Mermaid class diagram is in [`docs/class_diagram.md`](docs/class_diagram.md).

## 8. Package & Class Reference

### `model`

| Class | Description |
|-------|-------------|
| `User` *(abstract)* | Base account: id, username, password, full name, role. Abstract `getRoleDescription()`. Static counter of users created. |
| `Student` | Extends `User`; adds `rollNumber`. |
| `Admin` | Extends `User`; adds `department`. |
| `FeedbackTarget` *(abstract)* | Immutable `id` and `name`; abstract `getTargetType()` and `getDetails()`. |
| `Event` / `Course` / `Facility` | Concrete targets (date + venue / course code + instructor / location + hours). |
| `Feedback` | One review: id (`FB-<millis>`), student username, target type/id/name, rating, comment, timestamp. Overloaded constructors. |

### `service`

| Class / Interface | Responsibility |
|-------------------|----------------|
| `AuthService` | Registers students, authenticates users, creates the default admin, keeps a `HashMap` of users keyed by lowercase username. |
| `FeedbackService` | Holds predefined targets; validates and stores feedback (overloaded `submitFeedback`); enforces the 24-hour rule; provides history (sorted with a `Comparator`), all-feedback and per-category queries. |
| `Reportable` | Interface with `String generateReport()`. |
| `ReportService` | Implements `Reportable`; `generateReport()` and overloaded `generateReport(String targetType)` compute totals, averages, per-target stats (`TargetStat`) and highest/lowest rated targets. |
| `AutoSaveService` | `Runnable` daemon thread that periodically calls `saveUsers()` and `saveFeedback()`. |

### `storage`

| Class / Interface | Responsibility |
|-------------------|----------------|
| `Storage<T>` | Generic contract: `void save(List<T>)`, `List<T> load()`, both `throws IOException`. |
| `UserFileStorage` | `Storage<User>` → `data/users.csv`. Rebuilds `Student` or `Admin` polymorphically based on the `role` column. |
| `FeedbackFileStorage` | `Storage<Feedback>` → `data/feedback.csv`. |

### `ui`

| Class | Responsibility |
|-------|----------------|
| `MainFrame` | `JFrame` host (min. size 1020×680); switches between login and dashboards via `CardLayout`; saves data on window close. |
| `LoginPanel` | Sign-in and sign-up forms; notifies the frame through a `Consumer<User>` callback. |
| `StudentDashboard` | Submit feedback and history views. |
| `AdminDashboard` | KPI cards, searchable/filterable feedback table, report view. |
| `CustomComponents` | Custom-painted `ModernButton`, `StarRatingSelector`, alert banners, KPI cards. |
| `IconFactory` | Java2D vector icons. |
| `Theme` | Colour, font and spacing design tokens. |

### `util`

| Class | Responsibility |
|-------|----------------|
| `Validator` | `final` utility class with static validation methods and business-rule constants. |
| `InputHelper` | Safe console input (re-prompts on invalid numeric input). |

### `exception`

See [Exception Handling](#11-exception-handling).

## 9. Data Storage

Data is stored as CSV files in `data/`. The folder and files are created automatically if missing.

**`data/users.csv`**
```csv
id,username,password,fullName,role,extraField
```
`extraField` holds the roll number for students and the department for admins.

**`data/feedback.csv`**
```csv
feedbackId,studentUsername,targetType,targetId,targetName,rating,comment,timestamp
```

- Fields containing commas, quotes or newlines are quoted and escaped.
- `.gitignore` excludes `data/*` (except `.gitkeep`) so credentials and real feedback are never committed.
- To reset the system, stop the app and delete the CSV files; the default admin is re-created on the next launch.

## 10. Predefined Feedback Targets

| Type | ID | Name |
|------|----|------|
| Event | EVT-101 | Tech Fest 2026 |
| Event | EVT-102 | Sports Day 2026 |
| Event | EVT-103 | Cultural Night |
| Event | EVT-104 | Hack-the-Cloud Hackathon |
| Course | CRS-201 | Cloud Computing (CS401) |
| Course | CRS-202 | Data Structures & Algorithms (CS201) |
| Course | CRS-203 | Machine Learning & AI (CS450) |
| Course | CRS-204 | Database Management Systems (CS302) |
| Facility | FAC-301 | Central Library |
| Facility | FAC-302 | Hostel Mess & Dining |
| Facility | FAC-303 | Campus Wi-Fi Network |
| Facility | FAC-304 | Student Sports Complex |

To add a target, append a new `Event`, `Course` or `Facility` to the list in the `FeedbackService` constructor.

## 11. Exception Handling

All are custom **checked** exceptions (extend `java.lang.Exception`).

| Exception | Thrown when |
|-----------|-------------|
| `InvalidLoginException` | Username/password is wrong or null. |
| `DuplicateUserException` | Registering a username that already exists. |
| `InvalidFeedbackException` | Rating outside 1–5, or comment missing / outside 5–300 characters. |
| `DuplicateFeedbackException` | Same student reviews the same target again within 24 hours. |

Registration input problems (short username/password, blank name or roll number) raise `IllegalArgumentException`. I/O failures surface as `IOException` from the `Storage` layer and are reported to `stderr` by the services.

## 12. Concurrency (Auto-Save)

`AutoSaveService` implements `Runnable` and runs on a **daemon** thread named `AutoSave-Worker`. Every 30 seconds it saves users and feedback. `FeedbackService.submitFeedback` and `saveFeedback` are `synchronized` so that background saves and user actions don't corrupt shared state. The thread is interrupted and stopped on application exit, which also performs a final save.

## 13. OOP Concepts Demonstrated

| Concept | Where |
|---------|-------|
| Encapsulation | Private fields with getters/setters in all models |
| Abstraction / abstract classes | `User`, `FeedbackTarget` |
| Inheritance | `Student`/`Admin` → `User`; `Event`/`Course`/`Facility` → `FeedbackTarget`; Swing components extending `JFrame`/`JPanel`/`JButton` |
| Interfaces | `Storage<T>`, `Reportable` |
| Polymorphism (runtime) | Overridden `getRoleDescription()`, `toString()`, `generateReport()`; `UserFileStorage` returns `Student`/`Admin` as `User` |
| Overloading | `submitFeedback(...)`, `generateReport(...)`, constructors |
| Constructor chaining | `this(...)` / `super(...)` |
| Static & final | `User.userCounter`, `Validator` constants, `final class Validator` |
| Generics | `Storage<T>` |
| Custom exceptions | Four checked exceptions |
| try-with-resources | CSV readers/writers |
| Collections & sorting | `ArrayList`, `HashMap`, `Comparator` |
| File I/O | `BufferedReader` / `BufferedWriter` |
| Multithreading | `AutoSaveService` |
| Event-driven GUI | `ActionListener`, `DocumentListener`, `WindowAdapter`, EDT |
| Functional interfaces | `Consumer<User>`, `Runnable` callbacks |

A file-by-file mapping is in [`docs/oop_concepts.md`](docs/oop_concepts.md).

## 14. Project Structure

```
SWE_A1/
├── data/                     # CSV storage (contents git-ignored)
│   └── .gitkeep
├── docs/
│   ├── class_diagram.md
│   ├── oop_concepts.md
│   ├── requirements.md       # SRS
│   └── sample_output.md
├── src/
│   ├── exception/            # 4 custom checked exceptions
│   ├── main/Main.java        # Entry point (GUI + CLI)
│   ├── model/                # Domain entities
│   ├── service/              # Business logic
│   ├── storage/              # Storage<T> + CSV implementations
│   ├── ui/                   # Swing presentation layer
│   └── util/                 # Validator, InputHelper
├── build_and_run.bat
├── build_and_run.sh
└── README.md
```

## 15. Known Limitations & Future Work

- **Plain-text passwords.** Passwords are stored unhashed in `users.csv` and the default admin password is hard-coded. Suitable for a lab project only; a production version should hash with salt (e.g. PBKDF2/bcrypt) and force an admin password change on first login.
- **Commas are banned** in usernames and passwords as a CSV-safety shortcut.
- **CSV is not a database** — no concurrent multi-process access, no transactions, whole-file rewrites on each save.
- **Targets are hard-coded**; there is no admin UI to add or remove them.
- **Single-machine only**; there is no network or multi-user server.
- Ideas: password hashing, admin target management, export reports to CSV/PDF, JUnit tests, migration to SQLite/JDBC, packaging as a runnable JAR.

## 16. Further Documentation

- [Software Requirements Specification](docs/requirements.md)
- [Class Diagram (Mermaid)](docs/class_diagram.md)
- [OOP Concepts Mapping](docs/oop_concepts.md)
- [Sample Console Output](docs/sample_output.md)
