# FixHub: internal tools for an IT support team

**English** · [Українська](README.uk.md)

Three small web apps I built for an IT support team: printer stock, instructions and shift reports in one place instead of paper.

> The code is not public. Screenshots use demo data.

## FixHub.Print

Printers, cartridges and consumables across several locations. The engineer picks a cartridge and issues it to an office and a person; the app writes off the stock and prepares a printable receipt.

![Dashboard](docs/screens/print-dashboard.png)

- Catalogue by brand, model and compatible consumables, with search and a cart.
- Low-stock alerts, repairs, transfers between locations.

![Catalogue](docs/screens/print-catalog.png)

## FixHub.Docs

A knowledge base with step-by-step instructions, so people find the answer themselves instead of calling support. Full-text search, tags, comments and a print view.

| Home | Article |
|---|---|
| ![](docs/screens/docs-home.png) | ![](docs/screens/docs-article.png) |

## FixHub.Raport

A single page that builds the daily shift report and exports a ready Word document in a few clicks.

## Stack

Python · Flask · SQLite · JavaScript · python-docx

## My role

All of it: requirements, design, development, deployment, training and updates.
