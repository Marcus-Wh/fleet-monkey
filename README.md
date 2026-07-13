# Fleet Monkey 🐒🔧

Desktop app for small fleet shops: service records, DOT/BIT inspections,
maintenance reminders, and defect tracking — with zero backend. Records
save as PDFs into a shared folder (OneDrive, Dropbox, a network drive,
anything that syncs), and every machine running the app stays in sync
through plain JSON files in that same folder.

Built with Electron and vanilla JavaScript. No framework, no bundler,
no database, no auth, no telemetry.

> **Status:** early — freshly forked from a production fleet tool.
> **Platform:** Windows 10 / 11.

---

## Features

### Service Record form
- Inspection checklist with per-item status dropdowns
- Brake pad thickness, tire tread/PSI per wheel position
- Safety devices, smoke test status, signature pad
- Auto-named, auto-filed PDFs (`<date>_<unit#>.pdf` in `YYYY-MM` folders)

### BIT Inspection (CHP 108)
- Digital replica of California's official CHP 108 (Rev. 6-05)
- Truck/Tractor (40-item) and Trailer (21-item) checklists
- One year-log per unit — each 90-day inspection fills the next column
- Prints as a one-page landscape PDF

### Fleet menu
- **Trackers** — custom maintenance reminders per unit, interval in days
  and/or miles/hours, with overdue / due-soon badges in the toolbar
- **Defects** — anything marked bad on a service record or BIT sheet is
  tracked until someone resolves it; manual logging too
- **Unit File** — everything about one unit in a single view: defects,
  trackers, history, mileage, inspections, PDFs

### Behind the scenes
- Shared JSON data with atomic writes (safe on sync services)
- Daily snapshot backups of all shared data (keeps 30 days)
- In-app auto-update from the shared folder (manifest + installer)
- Draft autosave, dark mode, admin-PIN-gated equipment manager

---

## Quick start

```bash
npm install
npm start
```

Requires Node.js 18+. On first run, click **Tools → Shared Folder** and
point the app at any folder — records and shared data land there.

### Tests

```bash
node test/static-checks.js   # syntax + IPC wiring, no Electron needed
npx electron test/smoke.js   # boots the renderer, 17 behavior checks
```

Both run in CI (GitHub Actions) on every push.

### Build a Windows installer

```bash
npm run build
```

Outputs to `dist/`. `electron-builder` on Windows needs Developer Mode
enabled to bypass symlink permission errors in `winCodeSign`.

---

## Configuration

Config lives at `%APPDATA%\fleet-monkey\fleet-monkey.json`:

| Key | Purpose | Default |
|---|---|---|
| `sharepointPath` | Shared folder where PDFs and fleet data live | `""` (prompted) |
| `adminPin` | PIN for the Equipment Manager | `0000` — **change before deploying** |

---

## Roadmap ideas

- Replace the sample equipment list with your own fleet (Equipment
  Manager in-app, or edit `fm-equipment.json` in the shared folder)
- License # field on equipment for BIT autofill
- Hashed admin PIN
- CSV export of history/mileage
- macOS/Linux builds

---

## Author

**Marcus White** — [github.com/Marcus-Wh](https://github.com/Marcus-Wh)

## License

[MIT](LICENSE)
