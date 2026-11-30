# E-Guard | Windows Endpoint Management and Audit

E-Guard gives IT teams one place to enroll Windows computers, apply access policies and review device activity. A local agent records events and applies rules on each endpoint. The web console turns those records into device-level audit trails.

**My role** · I developed E-Guard end to end, including the Windows agent, ASP.NET Core API, SQLite and SQL Server data layers, and Next.js management console. I built the workflows for licensing, enrollment, policy management, activity collection and reporting.

[Screenshot gallery](screenshots.md) · [Architecture and technical case study](technical-case-study.md) · [Product website](https://www.epromguard.com/en) · [Türkçe](README.tr.md)

## From device enrollment to audit

### Approve and organize Windows devices

IT reviews pending endpoints, assigns approved computers to groups and checks when each device last reported. The inventory shows connection status and links to application and URL logs.

![E-Guard device inventory with pending approvals, groups and online status](assets/en/console-device-inventory.png)

### Review the controls on the endpoint

The Windows agent shows what is enabled on the device, including USB, printing, installation and Windows administration controls. The same endpoint can be reviewed from the central console.

![E-Guard Windows agent showing access controls and their current states](assets/en/agent-access-controls.png)

### Trace activity and export a report

Open the warehouse terminal, review actions and window titles, and filter by date or text before exporting to Excel. This flow was exercised locally with sample records.

![Application audit on a warehouse terminal with filtering and Excel export](assets/en/console-application-audit.png)

## Feature overview

| Area | What the product supports |
| --- | --- |
| Accounts and sign-in | Account registration, email verification, one-time codes for sign-in, account password changes and a separate password for agent operations. |
| Licenses and enrollment | License activation, device limits and expiry, pending approval, and approval or rejection from the console. The agent surfaces approval and license status. |
| Device inventory and groups | Search by device or group, filter by group or status, edit display names and group assignments, remove devices and manage groups. The console derives online status from the latest heartbeat. |
| Application audit and policy | Review application names, window titles, timestamps and allowed or blocked status. Add or remove rules for applications or windows from the access views. |
| Web access | Review visited URLs on supported browsers, then add or remove website access rules. |
| USB storage | Log USB connections and restrict the use of USB storage. |
| Printing | Review print attempts with document and printer details, and restrict printing when the policy calls for it. |
| Software installation | Detect and record blocked installation attempts under the endpoint’s installation policy. |
| Windows tools | Control access to Task Manager, Registry Editor, User Accounts, Device Manager, System Configuration, MMC, Windows Settings and selected Control Panel items. |
| Screen capture | Enable periodic full-screen or application-specific captures, choose the interval and history limit, and review a device’s captures by date. |
| Search and Excel export | The console filters and exports application and URL logs. The desktop app also exports local USB, printing and installation-block logs. |
| Local collection and synchronization | SQLite holds cached policy and pending events. The agent sends record batches, checks for policy updates and reports device status separately. |
| Agent maintenance | The desktop status panel shows activity and controls. The agent includes a version check and installer update flow. |
| Plan and invoice requests | The web interface includes plan duration and device-count selection, billing profiles and invoice requests. |

The screens use fictional devices, policies and activity. The [gallery](screenshots.md) includes the central policy screen and explains how the English previews were prepared. The [technical case study](technical-case-study.md#local-validation) records what was verified locally.
