# Situation Awareness Monitoring

A free, one-page monitoring view for importers. Pick the Asian port your goods leave from and the European port they arrive at. The page shows whether ships on that route would have to change course if the Taiwan Strait were closed or a wide exclusion zone were declared around Taiwan, and roughly what that could add in time and cost per 40-foot container.

**Live page:** https://xavier-xvi.github.io/NAVAL_ROUTE_MONITORING/

It was inspired by a LinkedIn post by Stephane Peden (French Chamber Taiwan) suggesting that supplier risk should look at the shipping route, not only the supplier's location. This project is independent and not affiliated with him or the Chamber.

## What it shows

- Whether your port is blocked, delayed, contested or open in three scenarios: **Strait closed** (ships keep 100 nautical miles from Taiwan), **Wide exclusion zone** (200 nautical miles) and **Quarantine** (inspections of ships to and from Taiwan, no lane closed).
- Ports that lie inside a zone but are not Taiwan's own are shown as **contested**, not blocked, because a zone declared by China would not necessarily close China's own ports. No route cost is estimated for them.
- The extra sailing time and the extra fuel and ship cost for the longer route.
- A low / medium / large estimate of what a market reaction could add: higher freight rates, war-risk insurance, and waiting at ports.
- A map of the rerouted lane.

You do not need to know your shipping line or route. The page assumes ships leave from the port you pick and reach Europe via Singapore and the Suez Canal.

## Where the data comes from

| Input | Source | Date |
|---|---|---|
| Freight rates | Drewry World Container Index | 3 Dec 2026 |
| Fuel price | Engine, Singapore bunker prices | to 9 Dec 2026 |
| Ship charter rate | New ConTex index, via Container News | July 2026 |
| War-risk insurance levels | Marsh, via S&P Global | July 2026 |
| Port waiting times | Kuehne+Nagel, Lloyd's List, JCtrans and others | 2024 to 2025 |
| Coastlines | Natural Earth, via the `world-atlas` package | n/a |
| Sea distances to Europe | `searoute` package | n/a |

The links to each source are on the page, under "How the market effects were estimated, and sources".

## Limits, please read

- **No updates.** This is a snapshot from 17 December 2026. Nothing refreshes automatically. Rates, fuel prices and insurance levels change quickly, so check them again before you rely on the numbers.
- **Estimates, not forecasts.** There has never been a closure of the Taiwan Strait to learn from. The low, medium and large cases are borrowed from past crises (the 2022 drills, the Red Sea diversions of 2024, the 2021 shipping shortage). The multiples and percentages are my own judgement.
- **The exclusion distances are assumptions.** 100 and 200 nautical miles are my choices, not official figures.
- **The quarantine scenario has no precedent.** It is my judgement of a step short of a blockade.
- **Simplified routing.** Ships are assumed to sail from the port you pick to Europe via Singapore and Suez. Real services, transshipment and the Cape of Good Hope option are not modelled.
- **Not advice.** Do not use it for insurance, legal or financial decisions.

## Safe to use: it is just a web page

- The whole tool is **one HTML file** (`index.html`). There is no server, no database, no login and no account.
- It runs in your browser. Anything you type, such as a port or the value of your goods, **never leaves your device**.
- It makes **no requests to any other website**. The data is inside the file, and the page's security policy blocks loading anything from elsewhere.
- No cookies, no tracking, no analytics, no ads, and no AI or chat running behind it.
- The links to sources open in a new tab and send no referrer.
- You can read all of the code by opening the file or using "View source" in your browser. Visitors cannot change what is hosted here.
- The page is hosted by GitHub Pages, which, like any web host, may keep standard server logs of visits.

## Run it yourself

Download `index.html` and open it in any browser. It works offline.

## Questions or corrections

Open an issue on this repository.
