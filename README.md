# SwimBand

A low-cost waterproof swim-tracking wristband + coach/swimmer app.
This repository holds both halves of the project: the **app prototype** and the **wristband firmware**.

**Live demo:** https://swimband-demo.netlify.app/

## Files
- **`index.html`** — the app interface prototype (a single self-contained HTML file, demo data).
- **`swimband_firmware.ino`** — the firmware that runs on the wristband (Seeed XIAO nRF52840 / nRF52840 Sense).

## App — what it shows
- **Coach view** — live session with lap splits, attendance, manual entry of competition results, and a swimmer leaderboard.
- **Swimmer & Parent view** — profile, personal bests, a progress chart by category (training / competition / camp), a monthly summary, and a PDF report.
- **RU / EN** language toggle.

Open `index.html` in any web browser (Chrome, Safari, Edge) — no installation, no internet needed.

## Firmware — the wristband
A manual-timer version (no IMU required) for the Seeed XIAO nRF52840 board.
- Communicates with the app over Bluetooth Low Energy (BLE).
- Commands: start (`G`) and finish (`F`); it reports timer state and elapsed time.
- Build with the Arduino IDE: board core **Seeed nRF52 mbed-enabled Boards**, library **ArduinoBLE**, uploaded over USB.

## Note
The app is an interface demonstration with simulated data (sample swimmers), built to show how the real app should look and work. The production app will be built on top of this.

---

### SwimBand — кратко (RU)
Недорогой водонепроницаемый браслет для плавания и приложение для тренера и спортсмена.
В этом репозитории — прототип приложения (`index.html`) и прошивка браслета (`swimband_firmware.ino`).
Живая демо-версия: https://swimband-demo.netlify.app/ · Открывается в любом браузере.
