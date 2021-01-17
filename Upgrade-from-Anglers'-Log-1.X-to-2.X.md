## Description
Tests upgrading from Anglers' Log 1.X to 2.X. There's no way to automate installing old versions of the app, and importing data into those apps. The expectation here is that when a user upgrades, their data is migrated seamlessly, without loss of data.

## Platforms
iOS and Android

## Test Case
| Step | Description | Expected Output |
|---|---|---|
| 1 | Install 1.X version of Anglers' Log | Anglers' Log 1.X is installed. |
| 2 | Import a log | Log is filled with data. |
| 3 | Upgrade to Anglers' Log 2.X | Anglers' Log 2.X is installed. |
| 4 | Open the app | The data migration screen is shown. |
| 5 | Tap "Start" | Data is successfully imported. |
| 6 | Finish onboarding | All data is rendered in the app. |
