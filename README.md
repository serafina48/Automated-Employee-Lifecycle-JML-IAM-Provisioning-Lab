
# Automated Employee Lifecycle (JML) & IAM Provisioning Lab

## Overview
An automated Joiner, Mover, Leaver (JML) Identity and Access Management (IAM) system built with **Python**, **Keycloak**, **Docker**, and **SQLite**. This project simulates an HR system syncing employee status and department changes with an enterprise Identity Provider (IdP) via REST APIs.

## Architecture & Tech Stack
* **Identity Provider (IdP):** Keycloak (running locally in a Docker container)
* **Automation Engine:** Python (`requests`, `csv`, `sqlite3`)
* **HR Data Source & State Store:** `employees.csv` (HR input) & SQLite (`hr_records.db`)
* **Audit & Compliance Logging:** Timestamped UTC audit trail (`audit_log.txt`)

## Automated Workflows
1. **Joiner (Onboarding):** Detects new `active` employees, provisions Keycloak accounts via Admin REST API, populates user attributes (`department`, `role`, `employee_id`), and assigns the corresponding department group (`HR`, `IT`, or `Finance`).
2. **Mover (Department Transfer):** Detects changes in an active employee's department, revokes outdated group memberships, assigns the new department group, and updates user profile attributes.
3. **Leaver (Offboarding):** Detects employees marked `terminated`, strips all group memberships, disables the Keycloak account, and terminates active login sessions.

## Sample Audit Log Output
```text
[2026-12-05 08:15:10 UTC] [ONBOARDING_SUCCESS] jordan.smith@elevate.test - Account created for Jordan Smith (HR Specialist)
[2026-12-05 08:15:10 UTC] [GROUP_ASSIGNED] jordan.smith@elevate.test - Assigned to HR group as HR Specialist
[2026-12-05 08:22:41 UTC] [ACCESS_REVOKED] alex.brown@elevate.test - Removed from old department group: IT
[2026-12-05 08:22:41 UTC] [GROUP_ASSIGNED] alex.brown@elevate.test - Assigned to Finance group as IT Auditor
[2026-12-05 08:30:05 UTC] [OFFBOARD_GROUP_REMOVED] jordan.smith@elevate.test - Removed from group: HR
[2026-12-05 08:30:05 UTC] [OFFBOARD_ACCOUNT_DISABLED] jordan.smith@elevate.test - Account disabled and active sessions revoked
