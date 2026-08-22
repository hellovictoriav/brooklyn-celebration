# Deploy Love / Maybe / Pass → Scorecard Sheet (one-time)

Cannot finish from the box without a Google login in the Apps Script UI.

1. Open the Scorecard: https://docs.google.com/spreadsheets/d/17fXuYYrsyjKIUlYfVJmSmAf_ob1d3-dpAL6hBzge20Q/edit
2. Extensions → Apps Script
3. Paste `Code.gs` (creates / uses a **Votes** tab)
4. Deploy → New deployment → Web app
5. Execute as: Me · Who has access: Anyone
6. Copy the `/macros/s/.../exec` URL into `votes-config.json` as `{ "endpoint": "THAT_URL" }` and push

Until then: on-site votes stay in the browser; the Scorecard Sheet remains the primary collab with Jackie.
