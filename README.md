# Diaper Bank - Mobile Unit Inventory Tracker

A single-file HTML application for tracking inventory transfers from the downtown warehouse to the mobile unit.

## Features

- **Transfer Tab** — Log inventory movements with auto-calculated package totals (25 diapers/pkg, 15 pull-ups/pkg)
- **Movement Log** — View all transfers with daily stats (transfer count, total items, last transfer time)
- **End-of-Day Report** — Email summary to up to 3 recipients via mailto, copy to clipboard, or print. CSV export for Salesforce import.
- **Settings** — Configure operator name, unit name, source location. Add/remove inventory items.

## Default Inventory Items

- Diapers: Newborn through Size 7 (25 per package)
- Pull-Ups: 2T/3T, 3T/4T, 4T/5T (15 per package)
- Wipes
- Formula (oz): Yellow, Purple, Preterm, Soy, Hypoallergenic, EleCare
- Bottles, Diaper Rash Cream, Baby Wash, Baby Food

## How to Use

Open `diaper-bank-tracker.html` in any web browser. No server or installation required. All data saves in your browser's localStorage.
