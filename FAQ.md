> 🛰 **Sun-Moon Transit Predictor** wiki — [Home](Home) · [Setup](Setup) · [Usage](Usage) · [Advanced](Advanced) · [Reference](Reference) · [↩ README](https://github.com/joergs-git/sun-moon-transit-predictor#readme)

# ❓ FAQ & Troubleshooting

Quick answers to the questions newcomers hit most. Most "it doesn't work"
cases are one of two things: **dump1090 isn't delivering aircraft**, or the
**observer coordinates / Sun-Moon visibility** mean there's simply nothing to
predict right now. The checks below isolate which.

> Two services are involved, don't confuse them:
> **`dump1090-fa`** (the ADS-B receiver, serves `aircraft.json` on port **8080**)
> and **`stp.service`** (this predictor, serves the web UI on port **8081**).
> "No planes in the UI" is almost always the *former*.

---

## Receiver (dump1090-fa)

### How do I check that dump1090 is running?

Three levels, fastest to most thorough:

```bash
# 1. Is the service up?
systemctl status dump1090-fa --no-pager      # want: Active: active (running)
systemctl is-active dump1090-fa              # short form -> "active"

# 2. Is it actually delivering aircraft? (the real test)
curl -s localhost:8080/data/aircraft.json | head -c 400   # JSON with "aircraft":[…]
curl -s localhost:8080/data/aircraft.json | grep -o '"hex"' | wc -l   # how many planes right now

# 3. Visual: open the SkyAware map in a browser
#    http://<pi-ip>:8080/
```

`active (running)` only means the **process** is alive — the count in step 2
is what proves you're receiving. `0` can be perfectly normal at night or with
a poorly placed antenna; try again when planes are likely overhead.

### The service runs but I receive 0 aircraft

In order of likelihood:

- **No planes overhead / night** — ADS-B is line-of-sight; an empty sky is empty. Re-check during the day.
- **Antenna** — needs a clear view of the sky, ideally outdoors or at a window; indoors behind walls kills 1090 MHz.
- **USB port** — plug the RTL-SDR into a **USB-2** port. USB-3 ports are RF-noisy at 1090 MHz and measurably reduce range.
- **Gain** — leave the dump1090-fa default first. The log lines `adaptive: … stopping … scan here` are **normal** auto-gain tuning, not errors.

### Where do I put the antenna, and what range should I expect?

ADS-B at 1090 MHz is **strict line-of-sight** — whatever the antenna can
*see*, it receives; whatever blocks the view blocks the planes almost
completely. This dominates everything else, so placement matters far more
than the antenna model:

- **Buildings block signals immediately.** A house to your north means
  little to no aircraft signal *from the north* — you'll see a lopsided sky
  with a dead sector in that direction. Nothing's broken; that's the wall.
- **Height is everything.** A small antenna at ground level realistically
  reaches **~20–30 km**. The *same* antenna on a **rooftop** with a clear
  horizon can reach **up to ~500 km**; a good all-round target is **~100 km**.
- **Get it up high with a clear view.** The supplied coax is usually long
  enough to mount the antenna higher than the Pi — a **broomstick**, a tree
  **branch**, or the **corner/edge of the house wall** all work. Higher +
  clearer beats expensive every time.
- **Keep metal away.** Don't surround the antenna with metal (railings,
  poles, roof flashing, a metal mast right next to it) — it detunes and
  shadows the antenna. A little clearance in every direction helps.
- **Mount it vertical.** ADS-B is vertically polarised — the antenna should
  stand **upright (perpendicular to the ground)**, not tilted or horizontal.

You can see the effect directly on the SkyAware map (`http://<pi-ip>:8080/`):
a clear horizon gives a roughly circular coverage blob; obstructions show up
as missing wedges pointing at whatever is blocking the sky.

### "No supported devices found" / the SDR isn't detected

The Linux DVB-T TV driver grabs the stick before dump1090 can. Blacklist it
and reboot (the bootstrap installer does this for you):

```bash
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee /etc/modprobe.d/blacklist-rtl.conf
sudo reboot
```

After the reboot, `systemctl status dump1090-fa` should show it claiming the device.

### Do I need dump1090 at all? I already have PiAware / a network feed

No — point the app at your existing feed instead. Install with
`bootstrap-pi5.sh … | bash -s -- --no-dump1090` and set `adsb.url` in
`config/service.json` to your `aircraft.json` URL (e.g.
`http://192.168.1.50:8080/data/aircraft.json`). See
[Setup → ADS-B receiver](Setup#ads-b-receiver-setup-dump1090-fa--airnav-flightstick).

---

## Predictor service (stp)

### How do I check the predictor itself is running?

```bash
systemctl status stp.service --no-pager
journalctl -u stp.service -n 50 --no-pager   # recent log
```

A repeating `aircraft.json HTTP …` or `ECONNREFUSED` in that log means the
predictor can't reach dump1090 — fix the receiver first (above), or check
that `adsb.url` points at the right host/port.

### The web UI at `http://<pi-ip>:8081/` won't load

- Is the service up? `systemctl is-active stp.service`.
- Right address? Use the Pi's LAN IP and port **8081** (the predictor), **not** 8080 (that's the SkyAware map).
- On the Pi itself, `curl -s localhost:8081/ | head` should return HTML.

### I see aircraft, but never any transit predictions

Transits are **genuinely rare** — a plane has to cross the ~0.5° Sun or Moon
disc from *your exact spot*. Before assuming a bug, confirm:

- **Your coordinates are correct** — ⚙ Settings in the web UI (or `config/observer.json`). A wrong location moves the whole geometry.
- **The Sun or Moon is actually up** and above the **20° elevation floor** the engine uses — nothing is predicted for a body below the horizon.
- The **predictive watchlist** (24 h preview) shows upcoming geometry even when no plane is near yet — that's the place to look, not the live candidate list.

### The Pi shows the wrong time — e-paper clock, Pushover plan alerts or "best hours" are off by an hour

The predictions are **not** affected: every transit is computed in UTC. What you see is
the Pi's **system timezone**, which Raspberry Pi Imager copied from the computer you
flashed the card on — a card imaged in Germany and running in Portugal still says
`Europe/Berlin`. Set the observatory's zone once and restart the service so Node picks
it up:

```bash
timedatectl                                   # shows the current zone
sudo timedatectl set-timezone Europe/Lisbon   # Madeira: Atlantic/Madeira · Azores: Atlantic/Azores
sudo systemctl restart stp.service stp-display.service
```

Or pass `--timezone=Europe/Lisbon` (env `STP_TIMEZONE`) to the installer. Since v0.60.2 the
web UI header clock gets a dotted underline + explanatory tooltip whenever the Pi's zone
differs from your browser's, and Pushover plan alerts always print the zone (`… 14:05 WET`).
Note the web UI itself always formats times in **your browser's** zone.

### Where do I set my location?

⚙ **Settings** in the web UI (applies live, no restart). It writes
`config/observer.json`, which is **gitignored** — `git pull` and the nightly
auto-updater never overwrite it.

---

## Alerts, updates, the rest

### I get no Pushover alerts

- Enter your **user key + application token** in Settings and use the **test push** button to confirm delivery first.
- Alerts only fire **near a real event** (early candidate, then T-minus) — no upcoming transit means no push. That's expected, not a fault.
- For the separate **public mass-alert signup**, see [`alerts/README.md`](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/alerts/README.md).

### How do I update to the latest version?

The installer enables a **nightly auto-update** from `main` by default —
nothing to do. To update now, or if you installed with `--no-auto-update`:

```bash
cd ~/sun-moon-transit-predictor
git pull && npm install --omit=dev && sudo systemctl restart stp.service
```

Your `config/` and `data/` are never touched by an update.

### Does it need an internet connection?

The **prediction geometry is fully offline** (SGP4 for satellites,
`astronomy-engine` for Sun/Moon). Internet is only used for: refreshing
satellite **TLE** elements, sending **Pushover**, and the optional **OpenSky**
schedule augmentation. The core aircraft tracking works on a LAN with no
internet at all.

### The e-paper panel stays blank

Check the display service and wiring — full layout, pinout and signals are in
[`display/README.md`](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/display/README.md).

```bash
systemctl status stp-display.service --no-pager
```

---

## Off-road WiFi & networking

### The off-road Pi doesn't create its own WiFi — no `sunmoontransits` SSID appears

Two common causes:

1. **The auto-AP was never installed.** Since **v0.56.3** it's the **default** for an interactive install and auto-on when NetworkManager is already active, but it can still be absent — declined at the prompt, or a non-interactive install on a box not yet using NetworkManager (the stack is never switched silently). Install it with `sudo bash scripts/install-pi5.sh --with-wifi-ap` (needs a network briefly to fetch NetworkManager). Check whether it's there:
   ```bash
   systemctl status stp-wifi-failover.service     # "not-found" = feature not installed
   nmcli -t -f NAME connection show | grep sunmoontransits   # missing = no AP profile
   ```
2. **No WiFi country code set** (the usual silent killer). NetworkManager AP mode needs a **regulatory country** set and the radio unblocked, or the AP never starts:
   ```bash
   iw reg get                       # a country of "00" = UNSET → AP won't start
   sudo raspi-config nonint do_wifi_country DE   # your ISO country
   sudo rfkill unblock wifi
   sudo nmcli connection up sunmoontransits      # bring the AP up now
   ```
   (Installs since v0.56.1 set the country automatically; older ones need the two lines above once.)

**On Ethernet?** By design the AP is **suppressed while a wired link is up** (the box is already reachable). If the Pi is plugged into a foreign router at the new site, unplug the cable — or set `STP_WIFI_IGNORE_ETH=1` in `stp-wifi-failover.service`.

### The e-paper shows `SERVER OFFLINE` when I take the panel off-network

The panel renders **data** from its **Data source URL**. If that points at your *main* Pi (e.g. `192.168.1.15`) and you carry the panel out of range, it can't reach it → offline (`error 101` = network unreachable). For a **standalone** panel that uses its **own** predictor, blank the Data source URL: ⚙ Settings → E-paper → **Data source URL = (empty)** → it reads from the panel Pi's own service locally. (The panel Pi must run its own `stp.service` for that.)

---

## SharpCap capture & mount slew (Windows)

### `install.ps1` fails with "running scripts is disabled on this system"

That's Windows' Execution Policy, not a script error and not an admin problem. Run it via
`powershell -ExecutionPolicy Bypass -File .\install.ps1` (nothing permanent changes), or once
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. Details in [`scripts/sharpcap/README.md`](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/scripts/sharpcap/README.md).

### The mount won't slew / "ASCOM chooser unavailable"

Install the free **ASCOM Platform** (ascom-standards.org) on the SharpCap PC, then pick your mount
via the installer (`-ChooseMount`) or ⚙ Settings → Scopes → 🔭 Mount control → **Choose mount…**.
Mount control is **off by default** and **never slews to the Sun / in daylight**. Always **bench-test**
(Unpark → Slew → Park with someone watching) before arming the unattended sequence.

### Two camera rigs share one mount — which listener drives it?

Exactly **one**. Two ASCOM clients on one mount driver conflict. `-AddInstance` creates rig #2 **with
no mount**; keep the mount on rig #1 only (answer "No" to *"own mount?"*). Two *separate* mounts →
answer "own mount" (or `-MountProgId`) so rig #2 gets its own.

### "OK" but SharpCap recorded nothing

The listener replies `ok` the instant it *accepts* the trigger — the capture runs after. It almost
always aborts because **no camera is selected / live preview isn't running**. See the Troubleshooting
section of [`scripts/sharpcap/README.md`](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/scripts/sharpcap/README.md).

---

*Still stuck? Open an [issue](https://github.com/joergs-git/sun-moon-transit-predictor/issues) with the output of `systemctl status dump1090-fa stp.service` and the last ~30 lines of `journalctl -u stp.service`.*
