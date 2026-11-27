# FixHub: internal tools for an IT support team

Three small web apps I built for the IT support department of an organization with several buildings and a central warehouse.
They replaced paper logs and spreadsheets. The team has used them every day on its local network since early 2026.

> The client and its data are confidential, so the code is not public. Screenshots below use demo data.

| App | What it does | Version |
|---|---|---|
| **FixHub.Print** | Printers, cartridges and consumables across several locations | 3.6.0 |
| **FixHub.Docs** | Knowledge base with step-by-step technical instructions | 1.8.2 |
| **FixHub.Raport** | Daily shift report for the support team, generated as a Word document | 1.0.0 |

---

## FixHub.Print

**Before:** cartridges were tracked in a notebook. Nobody knew what was in stock in which building until a printer stopped,
and every handover needed a paper receipt written by hand.

**Now:** the support engineer picks a brand, a printer model and a compatible cartridge, adds it to the cart and issues it
to a specific office and person. The app writes off the stock, logs the operation and generates a printable receipt (.docx).

![Dashboard](docs/screens/print-dashboard.png)

- Catalogue by brand → model → compatible consumables, with search, favourites and a cart.
- Stock per location (buildings, warehouse), with low-stock and out-of-stock alerts on the dashboard.
- Issue log, repairs, transfers between locations, generated acts and receipts.
- Audit log of every change, admin panel, light and dark themes.

![Catalogue](docs/screens/print-catalog.png)

## FixHub.Docs

A portal where the support team keeps its instructions, like how to replace a cartridge, connect a network printer or set up a VPN.
Users look the answer up themselves instead of calling support.

| Home | Article |
|---|---|
| ![](docs/screens/docs-home.png) | ![](docs/screens/docs-article.png) |

- Sections, tags, top articles by views, related articles, comments, print view.
- Full-text search (SQLite FTS5) and a command palette on Ctrl+K.
- File sharing, admin panel, admin / viewer roles.
- Installable as a PWA, works on a phone inside the local network.

## FixHub.Raport

A single-page tool that builds the daily shift report in the required format: requests handled, cartridges refilled, who was on shift.
It runs entirely in the browser and exports a ready .docx. The report used to be typed by hand; now it takes a few clicks.

---

## How it is built

```mermaid
flowchart LR
  U[Engineers' browsers<br/>local network] --> W[Flask app]
  W --> DB[(SQLite)]
  W --> D[.docx generator]
  W --> F[File storage]
```

- Python + Flask, SQLite (WAL mode), server-rendered pages with vanilla JavaScript: no build step, easy for the client's admins to maintain.
- Runs on the client's Windows Server inside a closed network: no cloud, no CDN, all fonts and libraries are served locally.
- Semantic versioning, a changelog for every release (81 entries for FixHub.Print alone), written upgrade and rollback instructions.

## Stack

Python · Flask · SQLite · JavaScript · python-docx · PWA

## My role

All of it. I started by talking to the support team about how they actually work, then did the design, development, deployment on their server,
training, and I still ship updates.
