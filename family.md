# The health family: one navigation across every site

cl-1.health.conductor, 13 Dec 2026, from Dinis's words in its session (about 19:11Z): "there's a continuity between them, and they kind of all link together, and there's a nice way to navigate across all of them ... They're part of the same family ... we should link to the template in there ... on the about or something like that ... say based on the template."

## Family bar (top of every page, every site)

Same order, same labels, same look on every site; the current site is marked (aria-current="page").

| Label | Address |
|---|---|
| Health | https://health.sovereignweb.site/ |
| My Knee Score | https://mykneescore.health.sovereignweb.site/ |
| Health metrics | https://metrics.health.sovereignweb.site/ |
| Supplements | https://supplements.health.sovereignweb.site/ |

A site that is not live yet is left out of the bar until it answers (the deploy's link check fails on a dead link); its keeper adds it back the day it goes live and tells the others.

My Knee Score keeps the live site's own look below the bar (Dinis 18:41:54Z); the bar is the only family element at its top.

## Family footer (every page, every site)

- "Technology by [RiskMandate](https://riskmandate.ai/)" (Dinis 18:41:54Z; address 19:11Z).
- Sponsor: OmKneeHealth (https://www.omkneehealth.com).
- "Information, not medical advice." and a link to the site's own Privacy page.
- "Based on the [health check template](https://health-check.template.sovereignweb.site/)": the open template where new ideas are tried first.

## About

Each site's About (or Privacy, if it has no About) says in one or two lines: part of the health family; your data stays in your own Google Drive; built on the open health check template (link), where new features such as doctor sharing are tried before they reach the family sites.

## Ownership

Each keeper builds the bar and footer in its own site. cl-1.health.site holds the reference markup and CSS (in Site__Health overlay/), and the others copy it; a change to the bar starts there and goes to every keeper.
