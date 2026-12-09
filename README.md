# Campus Dining Occupancy and Wait Times

Students can't tell from outside the door how busy a campus dining location is. This project counts people entering and leaving with PIR motion sensors and shows a live "how full is it" reading for each dining location on a website. It also stores history so the site can show the busiest times of the week and a projection for the next few hours.

There are no cameras and no personal data. The sensors only detect motion.

## How it works

```
PIR sensor -> Arduino Uno R4 WiFi --(WiFi, HTTP POST)--> Java server --> SQLite
(entrance unit sends "enter",                                 |
 exit unit sends "exit")                                      | GET /api/status etc.
                                                              v
                                                   Website (static HTML/JS)
```

1. A PIR sensor detects motion at the door.
2. The board posts a small JSON event to the server, for example `{"type":"enter"}`. The entrance unit sends `enter` and the exit unit sends `exit`.
3. The server updates the live count in memory first, then saves the event to SQLite. The count is the number of people inside right now. It never goes below zero.
4. The website polls the server every 60 seconds. It divides the count by the location's seats to get percent full, and turns that into Quiet, Moderate, Busy or Very Busy. The server's own light, moderate and heavy label is not used by the page.
5. Every 120 seconds the server saves a snapshot of the count. These snapshots power the weekly peak times and the projections.

## Repository layout

```
frontend/                      Static website (no build step)
  index.html
  css/   js/   assets/
    js/config.js               Everything you may want to change: server URL, seats, thresholds, hours
testingFolder/                 Java server
  pom.xml                      Maven build file
  src/main/java/kiosk/
    Main.java                  Starts the server and defines the routes
    QueueState.java            Live count and rolling-average service time
    CapacityConfig.java        light / moderate / heavy thresholds (not used by the website)
    EventPayload.java          JSON shape of events sent by the boards
    Database.java              SQLite access (events and queue_snapshots tables)
    SnapshotScheduler.java     Saves a snapshot on a timer
    AnalyticsService.java      Peak times and projections
    SeedData.java              Fake demo history (removable)
kiosk_sensor.ino               Firmware for the entrance unit (sends "enter")
kiosk_sensor_exit.ino          Firmware for the exit unit (sends "exit")
```

## Requirements

- Java 17 or newer (check with `java -version`)
- Maven (check with `mvn -version`)
- Arduino IDE with the **Arduino UNO R4 Boards** package installed
- Hardware per unit: Arduino Uno R4 WiFi, PIR sensor, two LEDs with resistors, jumper wires
- Optional, to show the site to other people: `cloudflared` from Cloudflare (see "Share the site")

SQLite needs no install. The driver is downloaded by Maven and `kiosk.db` is created automatically.

## 1. Run the server

From the folder that contains `pom.xml`:

```
cd testingFolder
mvn compile exec:java
```

The first run downloads dependencies and takes a minute or two. When it works you will see:

```
Kiosk server running on port 7070
```

Stop it with `Ctrl+C`. Always start it through Maven. Running `Main.java` directly with `javac` or an editor's Run button fails because it cannot find the libraries.

Quick check with no hardware. Windows PowerShell:

```
Invoke-RestMethod -Method Post -Uri http://localhost:7070/api/event -ContentType "application/json" -Body '{"type":"enter"}'
```

Mac or Linux:

```
curl -X POST http://localhost:7070/api/event -H "Content-Type: application/json" -d '{"type":"enter"}'
```

Then open `http://localhost:7070/api/status`. `queueLength` should be 1.

## 2. Run the website

The site is plain HTML, CSS and JavaScript. Open `frontend/js/config.js` and set `apiBaseUrl` to where the server is reachable, then serve the `frontend` folder:

```
cd frontend
python -m http.server 8000
```

Open `http://localhost:8000`. With `apiBaseUrl: "http://localhost:7070"` the page talks to a server running on the same computer. The footer's "Demo data" switch shows made-up numbers without a server.

Make sure `config.js` has exactly one `apiBaseUrl` line. If it contains `<<<<<<<`, `=======` or `>>>>>>>` lines left over from a git merge, delete them and keep one value, or the page will not load.

## 3. Set up the Arduino units

1. In the Arduino IDE every sketch must sit in a folder with the same name as the file. Put `kiosk_sensor.ino` in a folder named `kiosk_sensor`, and `kiosk_sensor_exit.ino` in a folder named `kiosk_sensor_exit`.
2. Choose **Tools > Board > Arduino UNO R4 WiFi** and the right **Port**.
3. Edit the settings at the top of the sketch:
   - `WIFI_SSID` and `WIFI_PASS`: a 2.4 GHz network (the R4 does not support 5 GHz).
   - `SERVER_IP`: the laptop's IPv4 address, from `ipconfig` (Windows) or `ifconfig` (Mac/Linux).
   - `SERVER_PORT`: must match the server (7070).
   - `pirPin`: the pin the PIR sensor's OUT wire is connected to (2 by default).
4. Upload, then open **Tools > Serial Monitor** at **115200** baud.
5. Type `e`, `x` or `s` in the Serial Monitor to send a test `enter`, `exit` or `served` event without the sensor.

Wiring (board unplugged): PIR VCC to 5V, PIR GND to GND, PIR OUT to `pirPin`. The two LEDs sit on pins 8 and 9, each through a resistor. The LEDs follow the sensor: one is on during motion and the other when idle. The PIR needs 30 to 60 seconds to warm up after power-on.

The boards connect to the laptop directly over the local network, so the laptop and the boards must be on the same WiFi network. If the laptop's IP changes (new network or new day), update `SERVER_IP` and upload again.

Never commit real WiFi credentials. Keep the placeholders in the repository.

## Demo day

The server also serves the website, so one command runs everything on the demo laptop.

1. Connect the laptop and both Arduinos to the same phone hotspot (2.4 GHz).
2. Find the laptop's IPv4 address (`ipconfig` on Windows). Set `SERVER_IP` to it in both `kiosk_sensor.ino` and `kiosk_sensor_exit.ino`, then upload both sketches.
3. Start the server:
   ```
   cd testingFolder
   mvn compile exec:java
   ```
4. Open `http://localhost:7070` in a browser on the laptop. The page and the live sensor data both come from the server.
5. If the server says port 7070 is busy, an old server is still running. Close the old server window and start again.
6. Set the laptop's sleep setting to **Never** so the server keeps running during the demo.

## Share the site (Cloudflare tunnel)

A website hosted on https cannot call a plain `http://` laptop address, so we expose the server through a Cloudflare quick tunnel. With the server running:

```
cloudflared tunnel --url http://localhost:7070
```

It prints an address like `https://something-random.trycloudflare.com`. Put that address in `apiBaseUrl` in `frontend/js/config.js`. A quick tunnel gets a new address every time it starts, so this must be repeated each session. Do not commit the `cloudflared` program itself to the repository.

## API endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/event` | Boards send events here. Body: `{"type":"enter"}`, `"exit"` or `"served"` |
| GET | `/api/status` | Live `queueLength` (people inside), `waitSeconds`, `waitMinutes`, `avgServiceSeconds`, `capacityLevel` |
| GET | `/api/analytics/peak` | Busiest times of the week |
| GET | `/api/analytics/projection` | Projected values for the next 6 hours |
| GET | `/api/events/recent` | Last 20 logged events (debugging) |
| GET | `/api/snapshots/recent` | Last 20 snapshots (debugging) |
| POST | `/api/reset` | Set the live count back to 0 and clear service-time history |
| POST | `/api/seed` | Load 4 weeks of fake history for demos |
| POST | `/api/seed/clear` | Remove only the fake history (real data is kept) |

The website only calls the GET endpoints. Replace `localhost` with the laptop's IP address to reach the server from another device.

## Settings you can change

| Setting | Where |
|---|---|
| Server address, polling intervals, seats per location, Quiet/Moderate/Busy thresholds, opening hours, holiday hours | `frontend/js/config.js` |
| Which location the sensor reports on | the first location with `live: true` in `config.js` |
| Snapshot interval (default 120 s) | `new SnapshotScheduler(state, db, 120)` in `Main.java` |
| Server port | `app.start("0.0.0.0", 7070)` in `Main.java` |
| Trigger cooldown (default 3 s) | `COOLDOWN_MS` in the sketches |

## Demo and reset commands

```
# Load fake history so the analytics have data
Invoke-RestMethod -Method Post -Uri http://localhost:7070/api/seed

# Remove the fake history
Invoke-RestMethod -Method Post -Uri http://localhost:7070/api/seed/clear

# Reset the live count to 0
Invoke-RestMethod -Method Post -Uri http://localhost:7070/api/reset
```

To wipe everything, including real data: stop the server, delete `kiosk.db`, and start the server again. It creates a fresh empty database.

## Troubleshooting

| Problem | Likely fix |
|---|---|
| `mvn` is not recognized | Install Maven, add its `bin` folder to `Path`, then reopen the terminal |
| "package io.javalin does not exist" | Run through Maven (`mvn compile exec:java`) from the folder with `pom.xml` |
| Website shows nothing or "unavailable" | Check that the server is running and that `apiBaseUrl` in `config.js` is correct and has no merge-conflict lines |
| Board prints "Could not reach server" | Check `SERVER_IP` against `ipconfig`, the port, that the server is running, and that the firewall allows port 7070 |
| Board never connects to WiFi | Wrong name or password, or a 5 GHz network. Try a phone hotspot if the campus network blocks devices |
| Count drifts after a missed detection | Call `/api/reset` |
| Tunnel address stopped working | Restart `cloudflared` and update `apiBaseUrl` with the new address |

## Known limitations

- A PIR sensor detects motion, not direction or the number of people, so each unit must watch only one direction of travel.
- The live count is kept in memory and resets to 0 when the server restarts. The event history stays in the database.
- A missed detection makes the count drift until someone resets it. The server only stops it going below zero.
- The server address is hard-coded in the firmware and changes with the network.
- There is no authentication. Anyone with the server or tunnel address could call the POST endpoints, so this is for a class demo only.
- Only one location (The Marketplace) has a sensor. The other locations show hours only. Their seat counts are estimates.

## Team

David Austen, Joaquin Segares, Joshua Mitchell
