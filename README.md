# Automated Employee Lifecycle (JML) & IAM Provisioning

## Project Overview
This project implements an automated **Joiner-Mover-Leaver (JML)** Identity and Access Management (IAM) lifecycle workflow for a simulated organization, **Elevate Technologies**[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span). Using Python, Keycloak, and local data storage, the automation synchronizes HR employee records with Keycloak identity accounts—handling automated onboarding, department-based access updates, offboarding deprovisioning, and compliance audit logging[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span).

---

## Architecture & Tech Stack
* **Python (`jml_sync.py`):** Core automation engine that parses HR employee records and interacts with the Keycloak Admin REST API[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span).
* **Keycloak (Docker):** Open-source Identity and Access Management platform hosting the `Elevate-Company` realm, department groups, and user accounts[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).
* **CSV / SQLite:** Authoritative HR source of truth (`employees.csv`) tracking employee details, department assignments, and employment status (`active` vs. `terminated`)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
* **Postman:** Used for testing and validating Keycloak Admin REST API endpoints and authentication tokens[span_12](start_span)[span_12](end_span).

---

## Simulated Environment (`Elevate Technologies`)

### Departments & Access Groups
* **Human Resources (HR)**
* **Information Technology (IT)**
* **Finance**[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)

### Sample Employee Directory (`employees.csv`)
| Employee ID | Name | Email | Department | Role |
| :--- | :--- | :--- | :--- | :--- |
| `1001` | Jordan Smith | `jordan@elevate.test` | HR | HR Specialist |
| `1002` | Alex Brown | `alex@elevate.test` | IT | IT Administrator |
| `1003` | Taylor Jones | `taylor@elevate.test` | Finance | Financial Analyst |
| `1004` | Morgan Davis | `morgan@elevate.test` | IT | Help Desk |
| `1005` | Casey White | `casey@elevate.test` | HR | HR Manager |[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)

---

## Core Automation Capabilities

### 1. Joiner (Automated Onboarding)
* Reads new `active` employee records from `employees.csv`[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).
* Checks Keycloak to verify whether the account already exists to prevent duplicates[span_19](start_span)[span_19](end_span).
* Provisions new user accounts in the `Elevate-Company` realm[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span).
* Assigns the user to their corresponding department group (`HR`, `IT`, or `Finance`)[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span).
* Generates an onboarding confirmation and logs the provisioning event[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span).

### 2. Mover (Role & Department Transfer)
* Detects department changes for existing active employees[span_26](start_span)[span_26](end_span).
* Revokes previous department group memberships to enforce the Principle of Least Privilege[span_27](start_span)[span_27](end_span).
* Assigns the user to their new department group and records the access modification[span_28](start_span)[span_28](end_span).

### 3. Leaver (Automated Offboarding)
* Identifies records whose status changes from `active` to `terminated`[span_29](start_span)[span_29](end_span).
* Immediately disables the user account in Keycloak[span_30](start_span)[span_30](end_span).
* Strips all active group memberships to revoke access[span_31](start_span)[span_31](end_span).
* Records a timestamped entry in the audit log for compliance verification[span_32](start_span)[span_32](end_span).

---

## Setup & Execution

### Prerequisites
* Python 3.x (`requests` library installed)
* Docker Desktop running Keycloak locally

### Steps to Run
1. **Start Keycloak & Configure Realm:**
   * Launch the Keycloak container via Docker and access the Admin Console[span_33](start_span)[span_33](end_span).
   * Create a realm named `Elevate-Company`[span_34](start_span)[span_34](end_span).
   * Create three groups inside the realm: `HR`, `IT`, and `Finance`[span_35](start_span)[span_35](end_span).
2. **Prepare HR Data:**
   * Ensure `employees.csv` is populated with employee IDs, names, emails, departments, roles, and statuses (`active` or `terminated`)[span_36](start_span)[span_36](end_span)[span_37](start_span)[span_37](end_span)[span_38](start_span)[span_38](end_span).
3. **Execute Synchronization:**
   ```bash
   python jml_sync.py
