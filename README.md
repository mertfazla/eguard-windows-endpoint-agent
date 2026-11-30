# E-Guard | Windows Endpoint Management and Audit

[Türkçe](README.tr.md) · **English**

E-Guard gives IT teams one place to enroll Windows computers, apply access policies and review device activity. A local agent records events and applies rules on each endpoint. The web console turns those records into device-level audit trails.

**My role** · I developed E-Guard end to end, including the Windows agent, ASP.NET Core API, SQLite and SQL Server data layers, and Next.js management console. I built the workflows for licensing, enrollment, policy management, activity collection and reporting.

[Screenshot gallery](screenshots.md) · [Architecture and technical case study](technical-case-study.md) · [Product website](https://www.epromguard.com/en)

## From warehouse terminal enrollment to audit

The three screens follow one fictional warehouse terminal.

### 1. Enroll the terminal and check its status

- **Activation and approval** · A Windows agent activates with a license. IT approves or rejects the request from **Pending Approvals**.
- **Device and group** · IT can give **WH-OPS-07** the display name **Dispatch Terminal** and assign it to **Warehouse Ops**.
- **Connection status** · Periodic device reports drive the online indicator. The inventory shows the last report time and links to the device’s application and URL logs.

![E-Guard device inventory with pending approvals, groups and online status](assets/en/console-device-inventory.png)

- **In this example** · Seven devices count toward a 25-device license. Three requests are awaiting approval.

---

### 2. Apply access rules and keep recording locally

- **Central policies** · IT can configure USB storage, printing, software installation, Windows tool access and screen capture for the terminal. [Central policy screen](screenshots.md#central-access-settings)
- **Rules on the terminal** · The Windows agent applies the rules it has received. The desktop view shows which controls are active. Screen capture is off in this example.

![E-Guard Windows agent showing access controls and their current states](assets/en/agent-access-controls.png)

- **During a connection drop** · The agent can use cached rules and keep recording events in SQLite.
- **When the connection returns** · A separate sender can upload pending events in batches. Successful responses clear the uploaded events from the pending queue. Policy refresh and status reporting run separately.

---

### 3. Trace activity and export the relevant rows

- **Device activity** · The terminal’s application history shows the application, window title, last access time and outcome. The example includes a routine stock reconciliation and blocked installation attempts.
- **Filter and export** · IT can narrow the log to a shift by date, then search by application or window title. The Excel export uses the filtered rows.

![Application audit on a warehouse terminal with filtering and Excel export](assets/en/console-application-audit.png)

- **Verified locally** · I filtered the log to the stock reconciliation entry and checked the downloaded workbook. It contained the matching row and excluded the installation entry. [Validation details](technical-case-study.md#local-validation)

## How the Windows agent and console work together

- **Windows agent** · .NET 8 and WinForms handle activity collection and access decisions. React in WebView2 displays local activity and policy state.
- **Local storage** · SQLite holds settings, cached rules and events awaiting upload.
- **Central API and storage** · ASP.NET Core and SQL Server handle enrollment, policy retrieval, device status and central audit records.
- **Web console** · Next.js brings device approval, group management, policy changes and activity review into one place.

## Feature overview

### Account and device management

- **Accounts and sign-in** · Account registration, email verification, one-time codes for sign-in, account password changes and a separate password for agent operations.
- **Licenses and enrollment** · License activation, device limits and expiry, pending approval, and approval or rejection from the console. The agent surfaces approval and license status.
- **Device inventory and groups** · Search by device or group, filter by group or status, edit display names and group assignments, remove devices and manage groups. The console derives online status from the latest heartbeat.

### Activity and access controls

- **Application audit and policy** · Review application names, window titles, timestamps and allowed or blocked status. Add or remove rules for applications or windows from the access views.
- **Web access** · Review visited URLs on supported browsers, then add or remove website access rules.
- **USB storage** · Log USB connections and restrict the use of USB storage.
- **Printing** · Review print attempts with document and printer details, and restrict printing when the policy calls for it.
- **Software installation** · Detect and record blocked installation attempts under the endpoint’s installation policy.
- **Windows tools** · Control access to Task Manager, Registry Editor, User Accounts, Device Manager, System Configuration, MMC, Windows Settings and selected Control Panel items.
- **Screen capture** · Enable periodic full-screen or application-specific captures, choose the interval and history limit, and review a device’s captures by date.

### Reporting and synchronization

- **Search and Excel export** · The console filters and exports application and URL logs. The desktop app also exports local USB, printing and installation-block logs.
- **Local collection and synchronization** · SQLite holds cached policy and pending events. The agent sends record batches, checks for policy updates and reports device status separately.

### Maintenance and billing

- **Agent maintenance** · The desktop status panel shows activity and controls. The agent includes a version check and installer update flow.
- **Plan and invoice requests** · The web interface includes plan duration and device-count selection, billing profiles and invoice requests.

The screens use fictional devices, policies and activity. The [gallery](screenshots.md) includes the central policy screen and explains how the English previews were prepared. The [technical case study](technical-case-study.md#local-validation) records what was verified locally.
