# Automated Health Alert System

Turns the [Customer Health Score & Churn Prediction Model](https://github.com/melissamcgowan/Customer-Health-Score-Model) from a report you have to go check into a workflow that runs itself: set risk thresholds once, and every account that crosses them gets an alert with reasoning attached, ready to post straight to Slack.

**[Live demo →](#)** https://melissamcgowan.github.io/Automated-Health-Alert-System/

## What it does

- Two live thresholds — health score and churn probability — control which accounts get flagged, with the count of critical/warning/healthy accounts updating in real time as you move the sliders
- Every alert carries a plain-language reasoning line (which threshold tripped, at what value), not just a severity label
- Filter by segment
- **Send to Slack** on any individual alert, or **send all** at once — opens a preview of exactly what the Slack message would look like, since this demo has no live Slack workspace connected. In production this payload would POST to a Slack incoming webhook the moment an account crosses a threshold, so no one has to open a dashboard for it to fire.
- Load a real `scored_customers.csv` (matching the Health Score model's output schema) via the file picker, or use the built-in sample data to demo it standalone

## Input schema

Same as the Health Score model's output:

| column | type |
|---|---|
| `customer_id` | str |
| `segment` | str |
| `arr` | number |
| `health_score` | int (0–100) |
| `health_band` | str |
| `churn_probability` | float (0–1) |
| `churned` | bool |

## Tech

Single-file static app — vanilla HTML/CSS/JS, no build step, no dependencies. Deploys directly via GitHub Pages. Slack delivery is simulated client-side (no webhook wired up) so the project can be demoed without a live Slack workspace — swapping the simulated `openSlackPreview` call for a real `fetch()` to a Slack incoming webhook URL is the only change needed to make it live.

## Part of a larger portfolio

One piece of a broader AI-powered CS automation portfolio — see the [profile README](../) for the full set, including [Churn Save-Play Automation](../churn-save-play-automation), which this pairs with (this system detects and alerts; that one drafts the outreach).
