# Hospital Management System (HMS)

A desktop **Hospital Management System** built in **Java** with a **Swing GUI** and plain-text file persistence. Developed for **APU Medical Centre** as part of the **CT038-3-1-OODJ (Object Oriented Development with Java)** coursework at Asia Pacific University of Technology & Innovation (APU).

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Features by Role](#-features-by-role)
- [System Architecture](#-system-architecture)
- [OOP Principles Applied](#-oop-principles-applied)
- [Additional Features](#-additional-features)
- [Data Persistence & Default Credentials](#-data-persistence--default-credentials)
- [Getting Started](#-getting-started)
- [Limitations](#-limitations)
- [Contributors](#-contributors)

---

## 📖 Overview
The Hospital Management System (HMS) centralizes patient records, doctor schedules, medical assessments, prescriptions, billing, and feedback into a single layered Java application. Instead of using a single generic user account type, the system models hospital roles into four distinct subclasses—**Administrative Staff**, **Medical Manager**, **Doctor**, and **Patient**—each with its own dashboard, permissions, and workflows.

---

## 👥 Features by Role

### 1. Administrative Staff
- Full CRUD management for all user accounts (Admin Staff, Medical Managers, Doctors, Patients).
- Assign doctors to specific Medical Managers.
- Manage hospital assets (wards, consultation rooms, labs, and imaging rooms) and update their statuses.
- Configure base consultation rates and accepted insurance networks (with coverage percentages).
- Process lab and imaging service requests submitted by doctors.
- View aggregate hospital metrics and revenue reports.

### 2. Medical Manager
- Manage personal profile.
- Create and update clinical departments/specialties.
- View doctor profiles and shift rosters.
- Design assessment/check-up types with base costs and normal value ranges.
- Create and manage weekly shift rosters for doctors.
- Access the same hospital-wide medical and revenue reports as Administrative Staff.

### 3. Doctor
- Manage personal profile.
- Confirm, complete, or cancel assigned appointments.
- Log patient vitals and assessment results (triggers automated grading and billing).
- Issue digital prescriptions linked to patients and appointments.
- Submit lab or imaging service requests to Administrative Staff.

### 4. Patient
- Self-register a new patient account and manage personal profile.
- Browse available doctors by specialty and department.
- Book, reschedule, or cancel appointments.
- View read-only medical history (logged assessments and grades) and prescriptions.
- View and pay bills (with insurance discounts already applied).
- Submit ratings and feedback for doctors and visits.

---

## 🏗 System Architecture
The application follows a clean, layered architecture with no external database or application server:

```text
src/
└── hms/
    ├── model/        # Domain entities (User hierarchy, Appointment, Billing, Assessment, etc.)
    ├── repository/   # Generic Repository<T> base class + 14 concrete file repositories
    ├── service/      # Business logic (authentication, grading engine, billing, reports, notifications)
    └── gui/          # Java Swing windows, dashboards, and reusable EntityListPanel<T> component
data/                 # Plain-text CSV data files (*.txt)
```

- **Continuous Operation:** Closing any role dashboard returns the user to the shared login window rather than terminating the application.
- **Separation of Concerns:** Domain models and GUI components never read or write `.txt` files directly; all file I/O is isolated within `hms.repository`.

---

## 🧩 OOP Principles Applied
- **Encapsulation:** All fields across `hms.model` classes (e.g., `User`, `Patient`) are `private` and accessed strictly via public getters and setters, protecting sensitive fields like passwords and credit balances.
- **Abstraction:** 
  - `User` defines abstract contracts (`getRole()`, `getRoleLabel()`, `extraFields()`).
  - `Repository<T extends Identifiable>` abstracts all file I/O operations (`findAll()`, `findById()`, `add()`, `update()`, `delete()`, `saveAll()`), leaving concrete repositories to implement only `parse()` and `serialize()`.
- **Inheritance:** `AdminStaff`, `MedicalManager`, `Doctor`, and `Patient` extend `User`, inheriting common account attributes and login/profile behavior without duplicating code.
- **Polymorphism:**
  - *Runtime (Method Overriding):* Subclasses override `getRoleLabel()`, `getRole()`, and `extraFields()`, allowing `UserRepository` to persist users without type-checking.
  - *Compile-Time (Method Overloading):* Methods such as `AppointmentService.book()` (with or without a room ID) and `UserService.registerPatient()` (with or without an insurance network) provide flexible parameter lists.
  - *Interface Polymorphism:* `Billing` implements the `Payable` interface (`getAmountDue()`, `isSettled()`, `markSettled()`).

---

## ✨ Additional Features

### Automated Medical Grading & Insurance-Aware Billing
When a doctor logs an assessment result, `GradingEngine.classify()` compares the recorded value against the normal range defined in `AssessmentType` and assigns a grade with a corresponding billing multiplier:
- `NORMAL`: **1.0x** base cost
- `BORDERLINE`: **1.2x** base cost
- `CRITICAL`: **1.5x** base cost

`BillingService` then looks up the patient's insurance network coverage percentage, applies the discount, and automatically generates a `Billing` record on the patient's account.

### In-App Notifications on Login
`NotificationService` creates alerts across roles (e.g., notifying a doctor of a new appointment request, or notifying a patient of a new prescription or assessment result). Unread notifications are displayed in a dialog immediately upon login.

---

## 💾 Data Persistence & Default Credentials
All data is persisted as comma-separated plain-text files inside the `data/` directory:
- `users.txt`
- `departments.txt`
- `wards.txt`
- `assessment_types.txt`
- `assessments.txt`
- `appointments.txt`
- `prescriptions.txt`
- `billing.txt`
- `feedback.txt`
- `rosters.txt`
- `insurance.txt`
- `consultation_rates.txt`
- `service_requests.txt`
- `notifications.txt`

### Sample Seed Accounts (`data/users.txt`)
| Role | Username | Password | Name |
| :--- | :--- | :--- | :--- |
| **Administrative Staff** | `admin1` | `admin123` | Siti Admin |
| **Medical Manager** | `manager1` | `mgr123` | Dr. Farah Manager |
| **Medical Manager** | `manager2` | `mgr456` | Dr. Kumar Manager |
| **Doctor** | `doctor1` | `doc123` | Dr. Alan Tan |
| **Doctor** | `doctor2` | `doc456` | Dr. Mei Ling |
| **Patient** | `patient1` | `pat123` | Ahmad Zaki |
| **Patient** | `patient2` | `pat456` | Nurul Huda |

---

## 🚀 Getting Started

### Prerequisites
- **Java Development Kit (JDK)** (standard `javac` and `java` toolchain)

### Compile & Run
1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Compile the source files (adjust the source/output paths if your project uses a different folder structure):
   ```bash
   javac -d out $(find src -name "*.java")
   ```
3. Run the application from the project root so it can locate the `data/` directory:
   ```bash
   java -cp out hms.Main
   ```
   *(Replace `hms.Main` with your actual entry-point class name if different.)*

---

## ⚠️ Limitations
- **Single-User Desktop App:** Plain-text file persistence is not designed for concurrent multi-user access.
- **Plain-Text Passwords:** Passwords are stored unhashed in `users.txt` for coursework prototyping.
- **Manual ID Entry:** Relationships across forms (e.g., Department ID, Doctor ID, Insurance Network ID) rely on entering integer IDs manually.
- **No Conflict Detection:** Double-booking appointments and overlapping shift rosters are not automatically blocked.
- **Basic Date/Time Validation:** Date and time inputs are only checked for non-blank values rather than using a strict date picker or parser.
- **Standalone Consultation Rates:** Base consultation rates are not yet automatically billed when an appointment is completed without an assessment record.
- **Persistent Login Alerts:** Unread notifications are displayed on login, but `markRead()` is not yet invoked by the GUI, so alerts reappear on subsequent logins until removed from `notifications.txt`.

---

## 👨‍💻 Contributors (Group 36)
| Name | TP Number | Primary Contributions |
| :--- | :--- | :--- |
| **Mohammed Marwan Mohammed Khaled** | TP087063 | Core framework (`hms.model`, `Repository<T>`, `EntityListPanel<T>`), Login & Patient Registration, Administrative Staff Dashboard |
| **Ali Mohammed Ali Abdulhameed** | TP087490 | Medical Manager Dashboard, Doctor Dashboard, `GradingEngine` & `BillingService` |
| **Mirajul Alam** | TP091208 | Patient Dashboard, `Notification` & `NotificationService`, UML Diagrams, Documentation |

- **Module:** CT038-3-1-OODJ — Object Oriented Development with Java
- **Lecturer:** Annapriya Selvam
- **Institution:** Asia Pacific University of Technology & Innovation (APU)
- **Intake:** APU2F2606CS(CYB)