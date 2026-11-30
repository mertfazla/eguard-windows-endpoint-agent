# E-Guard application screens

[Project overview](README.md) · [Architecture and technical case study](technical-case-study.md) · [Türkçe görseller](screenshots.tr.md)

The four screens show the same fictional warehouse deployment as the Turkish gallery. English labels and sample names were translated in a local rendering of the original interface for these captures.

## Device inventory and pending approvals

Seven approved endpoints and three pending enrollments are visible. Group, status and recent heartbeats provide context before the operator opens a device’s audit view.

![E-Guard device inventory, pending approvals, groups and device status in English](assets/en/console-device-inventory.png)

## Application audit and Excel export

The warehouse terminal’s application log shows allowed and blocked activity, window titles and timestamps. Date and text filters narrow the report before Excel export.

![E-Guard application logs with date filtering and Excel export in English](assets/en/console-application-audit.png)

## Central access settings

The same terminal has central settings for USB, printing, installation and selected Windows tools. Screen capture is disabled in this example.

![E-Guard central policy settings for the warehouse terminal in English](assets/en/console-endpoint-policy.png)

## Windows agent

The desktop view shows local access controls and their effective states. It uses the original E-Guard Agent 1.2.14 renderer with simulated WebView2 messages.

![E-Guard Windows agent access controls in English](assets/en/agent-access-controls.png)

The web console received sample API responses. The path from inventory to filtered Excel export was exercised in a local browser. [Official product page](https://www.epromguard.com/en)
