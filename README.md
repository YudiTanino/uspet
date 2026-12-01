# USPet - Automatic Pet Feeder

ESP32-based automatic pet feeder with a web interface and Google Sheets as its database.

Group project for the course PMR3402 - Embedded Systems at Escola Politécnica da USP
(1st semester of 2022), developed by a team of four students. The project was originally kept
in the course's GitLab; this repository starts from its final version.

## Features

- **Scheduled meals:** the user sets the time and the amount of food (in grams) on the web page,
  and the schedule is stored in a spreadsheet.
- **Manual feeding:** an Open/Close button on the web page controls the dispenser valve.
- **Alerts** on the web page: *food running low*, from an infrared sensor in the dispenser,
  and *out of food*, detected when the valve is open but the weight of the bowl stops
  increasing, meaning no food is coming out.
- **Refill confirmation:** after the out-of-food alert, the feeder waits until the user confirms
  on the web page that the dispenser was refilled.
- **Pet detection:** if the pet comes close while food is being dispensed, the valve closes and
  reopens when it leaves, dispensing only the remaining amount.
- **Consumption log:** at the start of every hour, the weight of the bowl is saved to a second
  spreadsheet, where the consumption history is plotted.

## Hardware

| Component | Function | ESP32 pin |
|---|---|---|
| Load cell + HX711 | weighs the food in the bowl | DOUT 16, SCK 4 |
| Infrared sensor | detects food in the dispenser | 17 |
| Infrared sensor | detects the pet near the bowl | 5 |
| Servo motor | opens and closes the dispenser valve | 13 |

The prototype used a PET bottle as the food dispenser.

## System overview

```
valve commands, refill confirmation:   Browser       ──> ESP32
new scheduled meal:                    Browser       ──> Google Sheets
scheduled meals, current time:         Google Sheets ──> ESP32
bowl weight (every hour):              ESP32         ──> Google Sheets
```

Arrows show the direction of the data.

The web page is served by the ESP32 itself, and Google
Sheets is accessed through two Apps Script web apps, described below.

### Firmware

The firmware (`uspet.ino`) runs two FreeRTOS tasks that communicate through a queue:

- **Event task:** reads the sensors, serves the web page, syncs with the spreadsheet and turns
  what it observes into events (scheduled time, target weight reached, button pressed, pet
  detected, refill confirmed, and so on).
- **State machine task:** takes each event from the queue and looks up the next state and the
  action to execute in two transition matrices.

| State | Meaning |
|---|---|
| Valve closed | idle |
| Valve open (automatic) | dispensing a scheduled meal until the target weight is reached |
| Valve open (manual) | opened from the web page, until it is closed again |
| Waiting | dispensing paused: the pet is nearby, or the dispenser is empty and waits for refill confirmation |

```mermaid
stateDiagram
    direction LR
    state "Valve closed" as Closed
    state "Valve open (manual)" as OpenManual
    state "Valve open (automatic)" as OpenAuto
    state "Waiting" as Waiting

    [*] --> Closed
    Closed --> OpenManual: Open button
    OpenManual --> Closed: Close button
    Closed --> OpenAuto: scheduled time
    OpenAuto --> Closed: target weight reached
    OpenAuto --> Waiting: pet detected / out of food
    Waiting --> OpenAuto: pet left / refill confirmed
    Waiting --> Closed: scheduled time
```

### Google Apps Script

- `apps_script/script_read.gs`: returns the scheduled meals and the current time to the ESP32
  (`doGet`) and stores new meals sent by the web page form (`doPost`).
- `apps_script/script_write.gs`: appends the hourly weight readings to the history sheet.

## Setup

1. **Spreadsheets.** Create two spreadsheets:
   - one with a sheet named `Agendados`: headers `Hora`, `Minuto` and `Peso` in row 1, up to four
     meals in `A2:C5`, and the current hour, minute, day, month and year in `F4:F8`
     (for example, with formulas based on `NOW()`);
   - one with a sheet named `Historico`, which receives the weight log.
2. **Scripts.** Add each script to its spreadsheet (Extensions → Apps Script), replace `ID` with
   the spreadsheet ID and deploy it as a web app.
3. **Firmware.** In `uspet.ino`, fill in the Wi-Fi credentials and the script deployment IDs
   (`READ_SCRIPT_ID`, `WRITE_SCRIPT_ID`, and `FORM_SCRIPT_ID`, the deployment that receives the
   form, handled by `script_read.gs`).
4. Open the project in the Arduino IDE with ESP32 board support and the `ESP32Servo` and `HX711`
   libraries installed, and upload it to the board.
5. Open the Serial Monitor at 115200 baud to see the ESP32's IP address, and open that address in
   a browser on the same network.

## Limitations

- Scheduled meals are read from the spreadsheet and detected at the right time, but this version,
  the last one in the course repository, does not trigger the valve automatically; only the
  manual opening works.
- The "consumption history" button on the web page points to a page that is not part of this
  version. The history chart was made directly in the spreadsheet.
- There is no authentication: anyone on the same network can use the web page, and anyone with
  a script URL can write to the spreadsheets.
