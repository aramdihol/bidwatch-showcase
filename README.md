# BidWatch Guyana: tender alerts for local businesses

![BidWatch](screenshots/feature-graphic.png)

An Android app that alerts businesses when a government tender matching their trade and region is published, and reminds them before the bid deadline. A Django server reads the public tender list from the government portal (eprocure.gov.gy), sorts each tender into trades, and sends push and email alerts.

> **Showcase repo.** The full source is private. This repo has screenshots and an overview. Status: in closed testing on Google Play.

## What it does

| Part | Features |
|---|---|
| Collector | Reads the portal's public tender list on a schedule, gently: one list request per run, and one detail request only for tenders it hasn't seen |
| Trade sorting | Sorts each tender into trades by keywords, checking the title first so standard bid wording doesn't cause false matches |
| Alerts | Push notifications (Firebase) and email when a new tender matches a user's trades and regions; free plan alerts are delayed 24 hours |
| Reminders | Reminds users before the bid deadline for tenders they saved |
| App | Sign in, "For you" list, all tenders with search, tender details with a link to the official notice, saved tenders, trades and regions setup, delete my account |
| Monitoring | A daily health check warns if the collector stops finding tenders |

## Screenshots

| | | | | |
|---|---|---|---|---|
| ![Sign in](screenshots/1-sign-in.png) | ![For you](screenshots/2-for-you.png) | ![All tenders](screenshots/3-all.png) | ![Details](screenshots/4-details.png) | ![Settings](screenshots/5-settings.png) |
| Sign in | Matches for you | All tenders | Tender details | Plan and alerts |

## How it's built

- **App:** Flutter (Android), dark theme, push notifications with Firebase Cloud Messaging
- **Server:** Python 3.12, Django 5.2 + Django REST Framework, scheduled commands (collect every 3 hours, alerts hourly, reminders daily)
- **Deploy:** Docker
- **Tests:** 28 automated backend tests

Tender information comes from public government notices. Always check the official notice before bidding.

## Author

Built by **Amarnauth Ramdihol** (Guyana). More work: [github.com/aramdihol](https://github.com/aramdihol)

---

© 2026 Amarnauth Ramdihol. All rights reserved.
