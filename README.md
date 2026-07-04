# WasteLog

WasteLog, branded in Thai as ทิ้งน้อย, is a single role SaaS prototype for small restaurants and cafes that need a fast daily log of what was thrown away, why it was thrown away, and how much money it represented.

The prototype is a working Design Component flow. Records are stored in `localStorage`, calculations update from the in browser data model, and the same data powers the mobile owner view and the desktop back office dashboard.

## Repository

https://github.com/papayiw-git/waste-log

## What is included

| File | Purpose |
| --- | --- |
| `WasteLog.dc.html` | Direction A working app, brick red primary color, mobile bottom navigation, desktop dashboard |
| `WasteLog B.dc.html` | Direction B working app, herb green primary color, top tab navigation, ranking first home screen |
| `WasteLog Screens.dc.html` | Frame overview board with mounted app states |
| `support.js` | Design Component runtime |
| `screenshots/` | Repo documentation screenshots |

## Product facts

The app supports Thai and English labels, validation, sample records, empty state, error state, and success toasts. The mobile flow includes home, log waste, summary, empty state, and error state. The desktop dashboard shows KPI cards, trend bars, a reason breakdown, most wasted items, and a recent records table.

The log form includes item name, category, quantity, unit, cost per unit, reason, note, and a photo slot. It calculates estimated waste value while the user is entering the record. Sample data uses Thai cafe and restaurant items with plausible values.

## Run locally

Open `WasteLog.dc.html` or `WasteLog B.dc.html` directly in a modern browser. No build step is required. Internet access is used on first load for Google Fonts and Unsplash sample photos.

## Screenshots

![WasteLog design overview](screenshots/waste-log-design-overview.png)

| Direction A | Direction B |
| --- | --- |
| ![WasteLog Direction A mobile home](screenshots/waste-log-a-mobile-home.png) | ![WasteLog Direction B ranking](screenshots/waste-log-b-ranking.png) |
| ![WasteLog Direction A log form](screenshots/waste-log-a-log-form.png) | ![WasteLog Direction B log form](screenshots/waste-log-b-log-form.png) |
| ![WasteLog desktop table](screenshots/waste-log-a-desktop-table.png) | ![WasteLog desktop dashboard](screenshots/waste-log-desktop-dashboard.png) |

## Limitations

This is a prototype. Data is browser local only, there is no authentication, team model, backend sync, or real LINE integration. The photo attachment is represented in the UI but uploaded images are not stored. LINE and LIFF are noted as future deployment options, not implemented features.
