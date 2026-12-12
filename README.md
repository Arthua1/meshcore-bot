# MeshCore Bot

A stable information and auto-responder bot for MeshCore networks, designed for continuous operation on Raspberry Pi, virtual machines, and Linux servers.

The bot listens on a configurable MeshCore group channel and provides local weather data, next-day forecasts, HF propagation conditions, and locally calculated International Space Station position and pass predictions.

## Features

- MeshCore group channel support
- Configurable channel index and default region scope
- Default `pl-podlasie` scope for the `testy` channel
- UTF-8 byte-aware message limit for scoped channels
- Local weather readings from a file
- Next-day weather forecast from Open-Meteo
- Weather and forecast for any town in Poland, tolerant of missing diacritics, incomplete names, and typos
- Solar indices and band conditions from HamQSL
- Local ISS position and pass calculations using SGP4
- Periodic TLE updates from CelesTrak with local fallback cache
- Hop count of the received message in the `ping` reply
- Path of the received message with repeater hash prefixes and names
- Short-term caching of HamQSL and Open-Meteo responses
- Optional `config.json` override file, so local settings survive `git pull`
- Message queue and serialized replies
- Message deduplication (no per-sender rate limit)
- Serial connection watchdog with immediate exit on disconnect (for `systemd` restart)
- Messages queued on the companion while the bot was offline are discarded at startup
- Graceful shutdown on `SIGINT` and `SIGTERM`
- Suitable for `systemd`, Proxmox USB passthrough, and persistent UDEV device links

## Commands

- `test`, `t`, `ping` — reply with an ACK, sender name, local time, and hop count
- `path`, `p` — path of the message: hop count and the repeaters it passed through
- `pogoda`, `weather` — current local weather reading; `pogoda <town>` — current conditions for that town (Open-Meteo)
- `prognoza`, `weather_tomorrow` — next-day weather forecast; `prognoza <town>` — forecast for that town
- `solar`, `warunki`, `propa`, `dx` — solar indices and band conditions
- `infobot` — repository URL
- `help`, `pomoc` — short command list
- `iss`, `iss_gdzie` — current ISS reverse geoposition
- `iss_przelot`, `iss_pass`, `iss_lacznosc` — next ISS pass over the configured location

Example replies:

```text
ACK - SP4ABC - 18:42 - hops=2
ACK - SP4ABC - hops=2 path=a1(SP4IM Re)>7f(Wysoki K)
ACK - SP4XYZ - 18:43 - hops=0 SNR=9.5dB
ACK SFI=145 K=2 [Dzien] 80-40:P 20:G 15:G 10:F
ACK ISS 48.2N 21.7E h=421km
ACK Lomza: Pochmurnie T=1.2C RH=87% P=1013hPa Wiatr=12km/h SW poryw=25km/h
ACK Lomza: Jutro: Deszcz -2-3C WSW18km/h 1.5mm
ACK ISS 21.07 18:32-18:39 PL max=42deg SW>NE TCA=18:35
```

The time range returned by `iss_przelot`, `iss_pass`, or `iss_lacznosc` is the period during which the ISS remains above the configured minimum elevation, which is 10 degrees by default. A predicted pass does not guarantee that amateur radio equipment aboard the ISS is active.

## Requirements

- Linux
- Python 3.10 or newer
- MeshCore companion radio with firmware supporting the required commands
- Access to the radio serial port
- Internet access for HamQSL, Open-Meteo, periodic TLE updates, and the GeoNames list of towns

Python dependencies are pinned in `requirements.txt`:

```text
meshcore==2.3.24
skyfield==1.55
sgp4==2.27
```

`reverse_geocode` is optional. When installed, the `iss` reply includes the country below the station.

## Installation

```bash
git clone https://github.com/Arthua1/meshcore-bot.git
cd meshcore-bot

python3 -m venv venv
venv/bin/pip install --upgrade pip
venv/bin/pip install -r requirements.txt
```

Create a directory for the TLE cache, the node names cache (`nodes.json`), and the list of towns:

```bash
sudo install -d -o meshcore -g meshcore -m 0750 /var/lib/meshcore-bot
```

Change the owner and group if the service uses a different account.

Check the script and run it manually:

```bash
venv/bin/python -m py_compile meshbot.py
venv/bin/python meshbot.py
```

## Configuration

Default settings are stored in the `CONFIG` dictionary in `meshbot.py`.

To keep local settings out of the repository, copy `config.example.json` to `config.json` (next to `meshbot.py`) and change only the values you need. The file is merged over the defaults, so nested sections may contain only some keys. A different path can be given in the `MESHBOT_CONFIG` environment variable. `config.json` is ignored by git, so `git pull` does not conflict with local changes.

```bash
cp config.example.json config.json
```

### Serial port and channel

```python
"serial_port": "/dev/mesh_radio",
"baudrate": 115200,
"channel": {
    "index": 1,
    "name": "testy",
    "scope": "pl-podlasie",
    "set_default_scope": True,
    "max_payload_bytes": 120,
},
```

`set_default_scope` sets the companion's flood scope for the bot session at startup (`set_flood_scope`), so the bot's replies are sent with the configured region scope. The group channel scope should also be configured in the MeshCore app or companion settings.

Scoped channel messages have a smaller payload budget, so replies are limited by UTF-8 byte length rather than Python character count.

### Location

```python
"location": {
    "lat": 53.1325,
    "lon": 23.1688,
    "elevation_m": 150.0,
    "timezone": "Europe/Warsaw",
},
```

The location is used for weather forecasts, day/night propagation selection, and ISS pass predictions. `label` is the short tag shown in the ISS pass reply; set it to an empty string to omit it.

### Signal report

```python
"show_signal": True,
```

Adds the hop count to the `test`/`t`/`ping` reply. The SNR is added only for messages heard directly (`hops=0`): for messages relayed by repeaters the companion reports only the SNR of the last hop, which describes the link between the bot and its nearest repeater rather than the sender.

```python
"show_path": True,
"path_name_max_chars": 8,
"nodes_file": "/var/lib/meshcore-bot/nodes.json",
"nodes_max": 2000,
```

Enables the `path`/`p` command, which replies with the path of the received message, for example `path=a1(SP4IM Re)>7f(Wysoki K)`. Each hop is the public key prefix (1-3 bytes, depending on the sender's path hash mode) of a repeater that relayed the message, from the sender towards the bot. The name comes from the companion's contact list or, for repeaters that are not contacts, from adverts the bot has heard on air, and is cut to `path_name_max_chars` characters. Names from heard adverts are kept in `nodes_file` (default `/var/lib/meshcore-bot/nodes.json`, up to `nodes_max` entries), so they survive restarts; repeaters advertise only every few hours, so a freshly started bot may show bare prefixes for a while. A hop with no known name is shown as the bare prefix, and a prefix matching several repeaters as `prefix(?)`.

The companion reports only the hop count for channel messages, so at startup the bot reads the channel secret and enables channel log decryption in the `meshcore` library, which matches each message with the raw RX log entry of the same packet. If no matching entry is found, or the logged copy came over a different number of hops, only the hop count is shown. Long paths are cut by the reply size limit.

### Language

```python
"lang": "pl",
```

Supported values are `pl` and `en`. Command aliases for both languages remain available regardless of the selected reply language.

### Local weather file

```python
"weather": {
    "enabled": True,
    "file_path": "/tmp/netatmo_data.py",
    "max_age_seconds": 900,
},
```

The file is read as plain `key=value` data and is not executed as Python code:

```text
outside_temp=21.4
outside_Humidity=58
outside_Pressure=1015.2
wind_speed=7
wind_dir=245
wind_gust=14
```

Data older than `max_age_seconds` is reported as stale.

### Weather for other towns

```python
"places": {
    "enabled": True,
    "country": "PL",
    "file": "/var/lib/meshcore-bot/places_{country}.tsv",
    "refresh_days": 30,
    "fuzzy_cutoff": 0.8,
    "ascii_names": True,
},
```

`pogoda <town>` and `prognoza <town>` look the town up and reply with Open-Meteo data for it, starting with the name that was matched, so a wrong match is visible at once. Without a town the commands work as before (local weather file and the configured location). For other towns the current conditions come from the Open-Meteo model, not from a weather station.

At startup, and then every `refresh_days`, the bot downloads the GeoNames list of populated places for `country` (a few MB) and keeps only names, coordinates, population, and province in `file`. Names are compared without case and diacritics, so `lomza`, `LOMZA`, and `Łomża` are the same:

1. an exact name wins,
2. otherwise a name that starts with the text (`lomz`, `bialys`, `kedzierzyn`),
3. otherwise the most similar name, to catch typos (`Bialsytok`, `Warszwa`). Names below the `fuzzy_cutoff` similarity (0 to 1) are rejected.

When several places match equally well (there are dozens of villages named `Nowa Wieś`), the largest one is used. A province after a comma narrows the search: `prognoza Nowa Wies, podlaskie`. The province may be shortened or misspelt (`podl`, `podlaskie`, `woj. podlaskie`), and regional names such as `Podlasie`, `Mazowsze`, or `Mazury` are accepted.

If nothing matches, the bot replies `ERR: nie znam miejscowosci "..."` instead of guessing. `ascii_names` writes the matched name without Polish characters, like the other replies.

Until the list is downloaded, or if the download fails, the Open-Meteo geocoding API is used instead. It accepts incomplete names and missing diacritics but not typos.

### ISS

```python
"iss": {
    "enabled": True,
    "tle_file": "/var/lib/meshcore-bot/iss_25544.tle",
    "tle_refresh_seconds": 21600,
    "tle_warning_age_hours": 48,
    "tle_max_age_days": 10,
    "min_elevation_deg": 10.0,
    "prediction_hours": 72,
    "pass_cache_seconds": 900,
},
```

ISS orbital elements are downloaded periodically and stored locally. Current position and pass predictions are calculated on the host using Skyfield and SGP4, without calling an external pass prediction API for each request.

If CelesTrak is temporarily unavailable, the bot continues using the last valid TLE file. It marks data older than 48 hours and rejects orbital data older than 10 days.

## Running with systemd

An example unit is included as `meshcore-bot.service`:

```ini
[Unit]
Description=MeshCore Bot
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=meshcore
Group=meshcore
WorkingDirectory=/opt/meshcore-bot
ExecStart=/opt/meshcore-bot/venv/bin/python /opt/meshcore-bot/meshbot.py
Restart=on-failure
RestartSec=5
TimeoutStopSec=20

[Install]
WantedBy=multi-user.target
```

Install and start the service:

```bash
sudo cp meshcore-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now meshcore-bot.service
sudo systemctl status meshcore-bot.service
```

Follow the logs:

```bash
journalctl -u meshcore-bot.service -f
```

Adjust `User`, `Group`, `WorkingDirectory`, and `ExecStart` before installing the unit if your deployment uses different values.

## Persistent serial device name

A persistent UDEV symlink is recommended instead of relying on `/dev/ttyUSB0` or `/dev/ttyACM0`, especially with USB passthrough in virtual machines.

Inspect the device attributes:

```bash
udevadm info --attribute-walk --name=/dev/ttyUSB0
```

Example `/etc/udev/rules.d/99-mesh-radio.rules`:

```udev
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="mesh_radio"
```

Replace the vendor and product IDs with values matching your hardware, then reload the rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Updating

```bash
cd /opt/meshcore-bot
git pull
venv/bin/pip install -r requirements.txt
venv/bin/python -m py_compile meshbot.py
sudo systemctl restart meshcore-bot.service
```

## License

MIT. See `LICENSE` for details.
