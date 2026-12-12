# Aadidev Attendance Manager

A student attendance and analytics application for **AADIDEV VIDHAYA PEETA**.

## Current version

The first release is a browser-based application that can be hosted on GitHub Pages. It includes:

- Student register with add, edit and delete
- Configurable groups / divisions
- Bulk student import using CSV
- Daily attendance: Present, Absent, Leave and Half Day
- Date-wise attendance records
- Date-range reports and student-wise attendance percentages
- Configurable shortage thresholds (75%, 80%, 85% or 90%)
- CSV report export
- Full JSON backup and restore
- Responsive desktop and mobile layout

## Run locally

Open `index.html` in a modern browser, or serve this folder with a local static web server.

## Publish with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. The workflow in `.github/workflows/deploy.yml` deploys the website when changes are pushed to `main`.
4. Once the workflow completes, GitHub will show the published Pages URL in Settings → Pages.

## Important data note

This initial release stores data in the browser's local storage. It does **not** yet provide shared multi-user access, online synchronisation, server-side authentication or centralised backups. Browser data is specific to the browser/device and can be lost if site data is cleared. Use the built-in JSON backup regularly.

Before using this system for official student records across multiple staff members or devices, connect a secure database and authentication service (for example, Supabase), configure row-level security, and test restore procedures. Never put a database service-role secret in frontend code or in this repository.

## CSV student format

The importer accepts a header row with a required `Name` column and optional `Roll` and `Group` columns.

```csv
Name,Roll,Group
Ananya Rao,AVP001,Group A
Rahul Kumar,AVP002,Group B
```

## Repository

https://github.com/Abhishek11-b/aadidev-attendance-management
