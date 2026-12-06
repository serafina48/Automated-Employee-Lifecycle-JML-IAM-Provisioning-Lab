# Automated Employee Lifecycle (JML) & IAM Provisioning

## Project Overview
This project implements an automated **Joiner-Mover-Leaver (JML)** Identity and Access Management (IAM) lifecycle workflow for a simulated organization, **Elevate Technologies**. Using Python, Keycloak, and local data storage, the automation synchronizes HR employee records with Keycloak identity accounts—handling automated onboarding, department-based access updates, offboarding deprovisioning, and compliance audit logging.

---

## Architecture & Tech Stack
* **Python (`jml_sync.py`):** Core automation engine that parses HR employee records and interacts with the Keycloak Admin REST API.
* **Keycloak (Docker):** Open-source Identity and Access Management platform hosting the `Elevate-Company` realm, department groups, and user accounts.
* **CSV / SQLite:** Authoritative HR source of truth (`employees.csv`) tracking employee details, department assignments, and employment status (`active` vs. `terminated`).
* **Postman:** Used for testing and validating Keycloak Admin REST API endpoints and authentication tokens.

---

## Simulated Environment (`Elevate Technologies`)

### Departments & Access Groups
* **Human Resources (HR)**
* **Information Technology (IT)**
* **Finance**

### Sample Employee Directory (`employees.csv`)
| Employee ID | Name | Email | Department | Role |
| :--- | :--- | :--- | :--- | :--- |
| `1001` | Jordan Smith | `jordan@elevate.test` | HR | HR Specialist |
| `1002` | Alex Brown | `alex@elevate.test` | IT | IT Administrator |
| `1003` | Taylor Jones | `taylor@elevate.test` | Finance | Financial Analyst |
| `1004` | Morgan Davis | `morgan@elevate.test` | IT | Help Desk |
| `1005` | Casey White | `casey@elevate.test` | HR | HR Manager |

---

## Core Automation Capabilities

### 1. Joiner (Automated Onboarding)
* Reads new `active` employee records from `employees.csv`.
* Checks Keycloak to verify whether the account already exists to prevent duplicates.
* Provisions new user accounts in the `Elevate-Company` realm.
* Assigns the user to their corresponding department group (`HR`, `IT`, or `Finance`).
* Generates an onboarding confirmation and logs the provisioning event.

### 2. Mover (Role & Department Transfer)
* Detects department changes for existing active employees.
* Revokes previous department group memberships to enforce the Principle of Least Privilege.
* Assigns the user to their new department group and records the access modification.

### 3. Leaver (Automated Offboarding)
* Identifies records whose status changes from `active` to `terminated`.
* Immediately disables the user account in Keycloak.
* Strips all active group memberships to revoke access.
* Records a timestamped entry in the audit log for compliance verification.

---

## Setup & Execution

### Prerequisites
* Python 3.x (`requests` library installed)
* Docker Desktop running Keycloak locally

### Steps to Run
1. **Start Keycloak & Configure Realm:**
   * Launch the Keycloak container via Docker and access the Admin Console.
   * Create a realm named `Elevate-Company`.
   * Create three groups inside the realm: `HR`, `IT`, and `Finance`.
2. **Prepare HR Data:**
   * Ensure `employees.csv` is populated with employee IDs, names, emails, departments, roles, and statuses (`active` or `terminated`).
3. **Execute Synchronization:**
   ```bash
   python jml_sync.py
