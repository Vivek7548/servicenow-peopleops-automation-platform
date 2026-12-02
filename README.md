# Enterprise Workforce Lifecycle & PeopleOps Automation Platform (ServiceNow)

**Application Scope:** `x_2288762_enterp_0`  
**Platform:** ServiceNow (Custom Scoped Application)  
**Developer:** Vivek Deshmukh  

## Project Overview
An end-to-end ServiceNow Scoped Application built to automate core HR operations—including zero-touch employee onboarding, dynamic leave management, SLA-driven grievance resolution, role-based access governance, immutable audit logging, and real-time executive analytics.

## Key Technical Architecture & Features
- **Custom Data Model (13 Tables):** Built relational tables including `Employee`, `Onboarding Task` (extends `Task`), `Leave Request` (extends `Task`), `Leave Balance`, `Grievance` (extends `Task`), and `PeopleOps Audit Log`, along with scalable modules for `Attendance`, `Performance Review`, `Training Program`, `Employee Training`, `Escalation Matrix`, and `Exit Request`.
- **Server-Side Automation:** Business Rules for auto-generating HR/IT/Payroll onboarding tasks, deducting leave balances upon approval (`12` to `10` days), SLA priority routing, and immutable audit logging.
- **Client-Side Scripting & UI Governance:** `GlideAjax` + Client-Callable `Script Include` (`AbstractAjaxProcessor`) for real-time leave balance lookup, automatic day calculation, and `UI Policies` locking calculated fields (`Total Days` read-only, `Reason` mandatory).
- **Process Automation (Flow Designer):** Dynamic manager approval workflow (`Employee -> Manager -> User Account`) and automated grievance SLA escalation flow.
- **Security & Analytics:** 21 custom roles, 53 Access Control Lists (ACLs), and a live Platform Analytics Dashboard (*PeopleOps Workforce & Leave Overview*).

## Repository Contents
- **Update Set (`.xml`):** Complete scoped application package (`483 Customer Updates`) ready for import into any ServiceNow instance.
- **Project Submission Report (`.docx` / `.pdf`):** Full architectural documentation, data model details, and end-to-end test execution results (`TC-01` to `TC-03`).

## How to Import & Run in ServiceNow
1. Download the `.xml` Update Set file from this repository.
2. Log in to your ServiceNow Personal Developer Instance (PDI).
3. Navigate to **All > System Update Sets > Retrieved Update Sets**.
4. Click **Import Update Set from XML**, upload the `.xml` file, click **Preview Update Set**, and then **Commit Update Set**.
5. Open **All > Enterprise Workforce Lifecycle** to run the live application and view the **PeopleOps Workforce & Leave Overview** dashboard.
