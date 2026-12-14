# Baremepaie — French Payroll, Labor Law & Freelance Calculators

100% client-side, privacy-first suite of **55+ French payroll, labor law, CAF benefits, and freelancer calculators & guides**, deployed as prerendered static HTML on Cloudflare Pages.

- **Live Hub:** [baremepaie.com](https://baremepaie.com)
- **Architecture Write-up (DEV.to):** [Why I Built 22 French Payroll & Freelance Calculators as 100% Client-Side Static HTML](https://dev.to/mohamed_hosayni_2351c83ea/why-i-built-22-french-payroll-freelance-calculators-as-100-client-side-static-html-2fmi)

## Key Calculators

- [Calculateur Salaire Brut en Net](https://baremepaie.com/calculateur-brut-net) — Instant net salary & income tax estimation
- [Comparateur EURL vs. SASU](https://baremepaie.com/calculateur-eurl-sasu) — Social contributions, dividends & net income comparison
- [Calculateur Temps Partiel Thérapeutique](https://baremepaie.com/calculateur-temps-partiel-therapeutique) — IJSS & employer top-up simulation
- [Calculateur Prime d'Activité](https://baremepaie.com/calculateur-prime-activite) — CAF eligibility & monthly amount estimate

## Architecture & Privacy

- **Zero Backend:** All statutory French social security calculations (SMIC, PMSS, CSG/CRDS, micro-entrepreneur rates) run locally in the browser. No salary or personal figures leave the user's device.
- **Prerendered Static HTML:** Built with React, Vite, and Tailwind CSS and served as flat `.html` pages on Cloudflare Pages for sub-200ms TTFB.
- **Official Sources:** Formulas follow official French statutory parameters published by URSSAF, Service-Public.fr, and Légifrance.

## Disclaimer

Calculations are provided for informational and simulation purposes only and do not replace official payroll statements or advice from a certified accountant.
