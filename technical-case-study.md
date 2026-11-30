# E-Guard technical case study

[Project overview](README.md) · [Application screens](screenshots.md) · [Türkçe teknik inceleme](technical-case-study.tr.md)

## Operating context

An IT team managing shared warehouse terminals, office workstations and production PCs needs to approve new devices, apply access rules and review what happened during a shift. A laptop can leave the corporate network and a shared terminal can briefly lose connectivity. E-Guard combines local Windows enforcement, durable event staging and a central console for follow-up.

## Architecture examined locally

```mermaid
flowchart LR
    agent["Windows agent<br/>.NET 8 and WinForms"]
    ui["Desktop interface<br/>React in WebView2"]
    store["Local SQLite<br/>Settings and pending events"]
    api["ASP.NET Core API<br/>Enrollment, policy, status and audit"]
    db["SQL Server<br/>Fleet and activity records"]
    web["Management console<br/>Next.js and React"]

    ui <-->|"Local status and settings"| agent
    agent <--> store
    agent -->|"Enrollment, heartbeats and event batches"| api
    api -->|"Settings and rule updates"| agent
    api <--> db
    web <-->|"Device approval, audit and policy changes"| api
```

| Surface | Implementation |
| --- | --- |
| Windows agent | C#/.NET 8 WinForms process with a React renderer hosted in WebView2. The native layer owns collection, access checks, local persistence and synchronization. |
| Local state | SQLite stores settings, cached lists, local logs and pending event records. Application, URL, USB, print and installation logs have separate queues. Screen captures follow a separate upload path. |
| API and storage | ASP.NET Core on .NET 9 and SQL Server. Endpoints cover account authentication, license and device enrollment, status, groups, settings, rule lists, event ingestion and reporting. |
| Web console | Next.js, React and TypeScript. The main dashboard fetches device and group data through an aggregate API. The console fetches status separately and refreshes it periodically. |

## Engineering decisions

### Device identity and approval

A newly activated agent can wait for administrator approval. The operator can review pending machines before they join the approved inventory. Device records carry group membership and an optional operator-friendly display name. The API derives online state from recent heartbeats, so the inventory can display devices whose most recent status is stale.

### Separate policy, status and event delivery

Settings and application/URL rule lists have dedicated synchronization services. Local access decisions can use cached settings. Separately, the activity producer writes records to local pending tables. The bulk sender checks for work on a timer and sends when the count or elapsed-time threshold is met. It skips empty queues and clears records after a successful response in the reviewed send paths. This reduces idle requests and lets event collection continue during a server interruption.

Browser observation in the reviewed Windows agent uses foreground-window context and Windows UI Automation on supported browsers. The local web component serves a blocked-access notice. USB, printing, software installation and selected system-tool controls have their own implementation paths.

### Review one machine from inventory to audit

The operator can open a device, switch between application and URL event views, search activity and narrow the date range before exporting to Excel. Device policy views expose USB, printing, installation, system-tool and screen-capture settings. Application and URL rules are also available through dedicated access views.

### Screen capture and account boundaries

Screen capture has configurable enablement, interval, source and history limit. Upload and review are separate from text log delivery. The web application has account authentication, an OTP sign-in flow, license validation and device approval. E-Guard’s product terms and privacy policy describe corporate administration and the handling of employee activity. The portfolio fixtures contain fictional devices, records and account identifiers. [Vendor privacy policy](https://www.epromguard.com/en/privacy-policy) · [Vendor terms](https://www.epromguard.com/en/terms-of-service)

### License, maintenance and billing

The console shows license expiry and the approved endpoint count against the device limit. The agent exposes pending approval and license expiry in its local UI. The desktop app has a version check and an installer-based update flow. The console also includes plan term and device-count selection, billing profiles and invoice requests.

## Example workflow

A warehouse terminal requests enrollment. IT approves it, assigns it to the warehouse group and reviews the device’s USB and software installation controls. If connectivity drops, the console eventually reflects the stale heartbeat. The agent’s local pending records provide the handoff to the asynchronous sender. When reviewing that terminal’s activity, IT filters the log by date and exports the relevant rows.

## Local validation

The gallery shows the original console and desktop renderer with sample API responses and WebView2 messages. The browser test opened a device’s application log, applied a text filter and verified the rows in the downloaded Excel file. English screen labels and sample names were translated in the local capture. Windows enforcement, live screen capture, real device communications, updates and invoice requests were outside this demonstration.

[Product overview and feature descriptions](https://www.epromguard.com/en) · [Eprom Yazılım product page](https://www.epromyazilim.com/yazilimlarimiz/e-guard)
