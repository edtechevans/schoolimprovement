# AISG School Improvement Hub

A standalone, interactive School Improvement interface for Schoolwide, Elementary, Secondary and PLC goals. This project is intended as a reference implementation that can be cloned and integrated into the existing Growth & Reflection Hub.

## Run locally

No build step, package manager, credentials, database or external dependencies are required.

```sh
git clone https://github.com/edtechevans/schoolimprovement.git
cd schoolimprovement
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser. Alternatively, open `index.html` directly.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Application shell and navigation controls |
| `assets/styles.css` | AISG styling and responsive layout |
| `assets/goals.js` | Initial schoolwide, divisional and PLC goal data |
| `assets/app.js` | Navigation, rendering, editing, reviews and evidence handling |
| `README.md` | Setup and integration notes |

## Features

- Independent collapsible application and goals navigation, with accessible labels and hover tooltips.
- Expandable actions and separate measures of success.
- Four review checkpoints for Schoolwide and division goals (mid-year and end-year in 2026–27 and 2027–28); two checkpoints for PLC goals (2026–27 only).
- Review forms for implementation, evidence, impact, challenges and next steps.
- Evidence attachment controls and local editing.
- Export of locally edited goal data.

## Integration notes

The initial goal data is in `assets/goals.js`. It preserves the supplied prototype's content, including PLC placeholders where a goal was not supplied. The app uses browser localStorage; evidence is stored locally with review data. The navigation state also persists locally. There is no server-side publishing, authentication, shared file storage, or multi-user synchronisation. For production integration, replace the local persistence layer with the existing authenticated backend, use role-based permissions, store evidence securely on the server, and retain year-specific PLC goals and multi-year division goals. Avoid uploading personal or confidential evidence to the public repository.

## GitHub Pages

In the repository's **Settings → Pages**, select **Deploy from a branch**, select `main` and `/ (root)`, then save. Once deployed, the public site is expected at https://edtechevans.github.io/schoolimprovement/. All assets use relative paths, so the project can also be hosted under another subdirectory.

Clone or download the source using GitHub's **Code** menu.

## UI refresh (v3)
Each division opens on an overview. Accordion navigation remembers expanded sections; selected schoolwide goals precede Learning Frameworks & Crosswalks. View is the default; Edit enables changes. Review journey shows one checkpoint; desktop review editing uses a side drawer. Quantitative results are saved per checkpoint as review.metricResults, indexed to goal.metrics. Direct hash links point to goals and checkpoints; local changes are not shared by links. Original data and storage keys remain unchanged.
