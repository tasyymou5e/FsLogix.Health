# Screenshots

## Console mode (Linux test host, PowerShell 7.4.6)

| # | Command | Screenshot |
|---|---------|------------|
| 1 | `pwsh -NoProfile -File .\Start-FSLogixToolkit.ps1 -NoGui -Offline` | ![](01-console-healthcheck.png) |
| 2 | `pwsh -NoProfile -File .\Start-FSLogixToolkit.ps1 -NoGui -Offline -RepairPlan` | ![](02-repair-plan.png) |
| 3 | HTML report written by the `-NoGui` run (top of page) | ![](03-html-report.png) |
