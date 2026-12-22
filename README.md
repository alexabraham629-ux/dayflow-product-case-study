# DayFlow: product management case study of a live student app

DayFlow puts a student's timetable, reminders, news, brain games, notes and an AI planner on one screen. This repository holds the product work behind it: problem, users, MVP, prioritisation, KPIs, go-to-market plan and privacy review.

**[Open the live app](https://dayflow-bice-zeta.vercel.app/)** · **[Watch the one-minute demo](reports/demo.mp4)**

![Timetable and reminders screens](images/timetable_reminders.png)

## Team

A group project by Alex Abraham, Calvin Joseph and Ranit Kumar Ghosh.

## Problem

Students run their day across five or more apps, and several go unopened for days. Classes and deadlines get missed. Retention data points the same way: average Day-30 retention for productivity apps is 9.63% (OneSignal, 2024).

## What we did

- Proto-personas, user stories and a customer journey map
- MVP scope and low-fidelity wireframes
- Feature prioritisation with MoSCoW, RICE and Kano
- A North Star metric with KPIs for each funnel stage
- Freemium pricing, a phased launch plan with go / no-go gates and four A/B tests
- A privacy review against India's DPDP Act, 2023 and the GDPR

## Key decisions

- **North Star: Weekly Planned Days.** It counts days when a user opens the app and completes at least one timetable block or reminder. An hour of chess alone doesn't count.
- **Next release: calendar import.** It ranked first on RICE (56.0), because typing in a full timetable is where new users are likeliest to give up. Built-in AI came second (42.0).
- **Pilot targets:** 60% set-up completion on day 1, 30% D7 retention and 15% D30 retention.

![MoSCoW prioritisation](images/moscow.png)

## How the app works

A single-page web app on Vercel that installs to the home screen. Timetable, reminders, notes and scores stay in the browser's local storage. Two serverless APIs fetch news and call Google Gemini with the user's own key.

![DayFlow architecture](images/architecture.png)

## Limitations

The app has no analytics yet, so the KPIs are targets and nothing has been measured. RICE inputs are group estimates, and the personas still need checking against pilot users.

## Repository structure

```
├── reports/
│   ├── report.pdf    # Full report (24 pages)
│   ├── slides.pdf    # 10-slide pitch
│   └── demo.mp4      # One-minute product demo
└── images/           # Screens and diagrams
```

MBA coursework in Digital Product Management, CHRIST (Deemed to be University), December 2026.
