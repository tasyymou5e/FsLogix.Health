# Screenshots

Captured 2026-12-11 by running `Start-FSLogixToolkit.ps1` under **PowerShell 7.4.6** in console mode.

> Taken on a Linux test host without FSLogix, so most checks report `Skipped` or `Info` and the repair
> plan shows every action as `NotNeeded`. The WPF dashboard needs Windows and isn't shown.

| # | Command | Screenshot |
|---|---------|------------|
| 1 | `pwsh -NoProfile -File .\Start-FSLogixToolkit.ps1 -NoGui -Offline` | ![](01-console-healthcheck.png) |
| 2 | `pwsh -NoProfile -File .\Start-FSLogixToolkit.ps1 -NoGui -Offline -RepairPlan` | ![](02-repair-plan.png) |
| 3 | HTML report written by the `-NoGui` run (top of page) | ![](03-html-report.png) |
