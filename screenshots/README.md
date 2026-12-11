# Screenshots

## Dashboard (Windows 11, PowerShell 7)

Recorded 2026-12-11 on a Windows 11 Enterprise machine without FSLogix installed. In the second video the browser's
tab and bookmarks bar and a File Explorer window are blurred.

| File | What it shows |
|------|---------------|
| [dashboard-demo.mp4](dashboard-demo.mp4) | Tour of the dashboard: tabs, menus, export |
| [details-features.mp4](details-features.mp4) | Details pane, repair plan, Open Source links, WhatIf preview |
| ![](10-dashboard-overview.png) | Overview tab |
| ![](11-dashboard-office-containers.png) | Office Containers tab |
| ![](12-dashboard-repair-plan.png) | Repair plan dialog |
| ![](13-dashboard-repair-preview.png) | Repair preview (WhatIf) |
| ![](14-dashboard-errors-log.png) | Errors & Log tab |

## Console mode (Linux test host, PowerShell 7.4.6)

| # | Command | Screenshot |
|---|---------|------------|
| 1 | `pwsh -NoProfile -File .\Start-FSLogixToolkit.ps1 -NoGui -Offline` | ![](01-console-healthcheck.png) |
| 2 | `pwsh -NoProfile -File .\Start-FSLogixToolkit.ps1 -NoGui -Offline -RepairPlan` | ![](02-repair-plan.png) |
| 3 | HTML report written by the `-NoGui` run (top of page) | ![](03-html-report.png) |
