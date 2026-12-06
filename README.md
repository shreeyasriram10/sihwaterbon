# JalSuraksha — Water-Borne Disease Intelligence (SIH prototype)

A clickable front-end prototype for a Smart India Hackathon problem on water-borne disease surveillance. It shows how citizens, ASHA workers and health officials from village to national level could share one early-warning system.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Chart.js](https://img.shields.io/badge/Chart.js-4.4-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

## Problem
Outbreaks of cholera, diarrhoea and similar diseases after floods are often detected late. Community reports, water-quality tests and clinic data sit in separate systems.

## What the prototype shows
- Seven role dashboards: Citizen, ASHA Worker, Medical Officer, PHC Administrator, District, State and National officers
- Citizen symptom reporting, alerts, water-safety advisories and a language picker (UI only)
- ASHA household survey and an offline-sync status screen
- Chart.js case trends, village risk monitors, district and state comparisons
- A "digital twin" what-if panel: sliders feed a simple formula that projects case load, hospital load and medicine needs
- A health "copilot" chat that answers from a fixed set of canned replies

**Honest scope:** this is a UI prototype. All data is hard-coded sample data, sign-in is not checked, "AI" predictions are fixed text or formulas, and the "live" camera feeds play public sample videos. There is no backend.

## Run
Open `jalsuraksha.html` in a browser (Chart.js and fonts load from CDNs).

## Roadmap
Backend and database, real offline sync (service worker plus IndexedDB), a trained outbreak-risk model, and real map data.

Built by [Shreeya S](https://github.com/shreeyasriram10) for Smart India Hackathon. License: not yet specified.
