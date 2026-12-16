# MQTT stack: Mosquitto + Zigbee2MQTT + SLZB-06MG26U coordinator, for Home Assistant

[Mosquitto docs](https://mosquitto.org/man/mosquitto-conf-5.html) ·
[Zigbee2MQTT docs](https://www.zigbee2mqtt.io/guide/configuration/) ·
[Zigbee2MQTT secrets](https://www.zigbee2mqtt.io/guide/installation/14_securing.html) ·
[SLZB-06MG26U](https://smlight.tech/products/slzb-06mg26u)

Set up 2026-12-15/16 on **Patna** (Raspberry Pi 5, Dockhand).

- **Mosquitto** is the MQTT broker. Clients: Home Assistant, Zigbee2MQTT, later the FOSSiBOT F2400.
- **Zigbee2MQTT** runs the Zigbee network. It talks to the coordinator over the network (TCP), so no USB device
  is passed into the container.
- **The coordinator** is an SMLIGHT SLZB-06MG26U, named **Xenomorph-Hive**. It sits on the IoT network,
  connected by Ethernet and powered from the power station.
- One Dockhand stack, `mqtt`, so Zigbee2MQTT reaches the broker by name (`mosquitto`).
- Home Assistant runs with host networking and connects to `127.0.0.1:1883`.

| What | Value |
|---|---|
| Host | Patna, `192.168.1.11` |
| Broker | `192.168.1.11:1883` (from inside the stack: `mqtt://mosquitto:1883`) |
| Zigbee2MQTT web UI | `http://192.168.1.11:8099` (8080 inside the container; 8080 is taken on Patna) |
| Coordinator | SLZB-06MG26U "Xenomorph-Hive", `192.168.10.2` (IoT network), Zigbee socket TCP `6638` |
| Coordinator web UI | `http://192.168.10.2`, reachable only from the IoT network (laptop on the IoT Wi-Fi) |
| Coordinator IEEE | `0xe456acfffe639e61` (keep it: a replacement coordinator can take it over) |
| Firmware | SLZB-OS **v3.4.8**, radio **Zigbee Coordinator 20251223** = EmberZNet **8.0.3 GA** |
| Zigbee channel | **25** |
| Zigbee2MQTT | 2.14.4 at setup |
| Mosquitto users | `homeassistant`, `zigbee2mqtt` (later `fossibot`) |

Password manager entries:
- Mosquitto (Patna) – homeassistant
- Mosquitto (Patna) – zigbee2mqtt
- Zigbee2MQTT web page (Patna)
- SLZB-06MG26U (Patna Zigbee) – web
- SLZB-06MG26U (Patna Zigbee) – fallback AP

## 0. Before you start: radio and network

**Wi-Fi channels.** Zigbee and 2.4 GHz Wi-Fi share the band.
- Fix both UniFi APs' 2.4 GHz channels (no Auto), at 20 MHz width: 1st floor **Wi-Fi 1**, 2nd floor **Wi-Fi 6**.
  That leaves **Zigbee 25** clear. Don't move an AP to Auto or to Wi-Fi 11–13.
- Rule of thumb: Wi-Fi 1 + 6 → Zigbee 25, Wi-Fi 6 + 11 → Zigbee 15, Wi-Fi 1 + 11 → Zigbee 20. Avoid Zigbee 26.
- Check the neighbours with WiFiman first. Then check again with the coordinator's own energy scan (section 5).
  On 2026-12-16 it read, for ch 11–26: 33 48 45 38 60 49 48 22 24 28 30 28 20 22 **[25: 27]** 59, lower is
  better. No Wi-Fi was seen on 22–26. 23/24 read slightly lower, but some devices join only on 15/20/25.

**Coordinator placement.**
- 1st floor, near the router. Half a metre or more from the router, the Pi, the DC boost converter and the
  chargers, and away from USB 3 devices.
- About 2 m from the AP is fine.
- High and in the open rather than inside a metal cabinet, antenna straight up.

**Addresses and firewall.**
- IoT network `192.168.10.0/24`, gateway `.1`, DHCP pool `.101`–`.254`. That leaves `.2`–`.100` for fixed
  addresses; the coordinator takes `.2`.
- In UniFi: set a **fixed IP `192.168.10.2`** for the coordinator, and set the router port it plugs into to the
  **IoT** network (native network).
- The UniFi rule "Allow HA → IoT" (source Patna) lets Zigbee2MQTT reach the coordinator. Traffic from Patna to IoT
  is routed, not NATed, so the coordinator sees `192.168.1.11`, also from the container.

## 1. Folders and config files

Create two Mosquitto passwords (`homeassistant` and `zigbee2mqtt`) and a web UI token. Keep them in the password
manager.

```bash
openssl rand -hex 24     # the Zigbee2MQTT web UI token
```

```bash
sudo mkdir -p /opt/docker/mosquitto/config /opt/docker/mosquitto/data /opt/docker/zigbee2mqtt/data
```

`/opt/docker/mosquitto/config/mosquitto.conf`:

```conf
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwd

persistence true
persistence_location /mosquitto/data/

log_dest stdout
log_type error
log_type warning
log_type notice
```

`/opt/docker/zigbee2mqtt/data/configuration.yaml`, the version for the **first start only**:

```yaml
homeassistant:
  enabled: true

mqtt:
  base_topic: zigbee2mqtt
  server: mqtt://mosquitto:1883
  user: zigbee2mqtt
  password: '!secret.yaml mqtt_password'

serial:
  port: tcp://192.168.10.2:6638
  adapter: ember
  baudrate: 115200

frontend:
  enabled: true
  port: 8080
  auth_token: '!secret.yaml frontend_token'

advanced:
  # Set BEFORE the first start: changing it later means re-pairing every device.
  channel: 25
  network_key: GENERATE
  pan_id: GENERATE
  ext_pan_id: GENERATE
  log_level: warning
  log_output:
    - console
  last_seen: ISO_8601

availability:
  enabled: true
```

⚠ **On its first start Zigbee2MQTT rewrites this file:**
- `GENERATE` is replaced by the real network keys;
- the comments are dropped;
- `version: 5` is added.

**From then on that server file is the original.** Never overwrite it with an older copy. A copy with `GENERATE`
or placeholder keys makes Zigbee2MQTT create a new network, and every device would have to be paired again.
Change settings on the server or in the web UI.

To get a copy without the keys (for notes):

```bash
sudo grep -vE '^\s*- [0-9]+\s*$' /opt/docker/zigbee2mqtt/data/configuration.yaml | sed -E 's/^(\s*pan_id:).*/\1 <on Patna>/'
```

`/opt/docker/zigbee2mqtt/data/secret.yaml`:

```bash
sudo nano /opt/docker/zigbee2mqtt/data/secret.yaml
```

```yaml
mqtt_password: 'the-zigbee2mqtt-password'
frontend_token: the-token
```

⚠ **Single-quote a password that has special characters** (`# : @ % & * !` etc.). Without quotes Zigbee2MQTT refuses
to start with "secret.yaml is invalid". A `'` inside the password is written twice: `''`.

```bash
sudo chmod 600 /opt/docker/zigbee2mqtt/data/secret.yaml
```

## 2. Mosquitto passwords

`mosquitto_passwd` stores only a hash. Each client keeps the plain password itself: HA in its MQTT integration,
Zigbee2MQTT in `secret.yaml`. Typing the password at the prompt keeps it out of the shell history.

```bash
# -c creates the file: use it ONLY for the first user, it wipes an existing file
sudo docker run --rm -it -v /opt/docker/mosquitto/config:/mosquitto/config eclipse-mosquitto:2 \
  mosquitto_passwd -c /mosquitto/config/passwd homeassistant
# every further user: no -c
sudo docker run --rm -it -v /opt/docker/mosquitto/config:/mosquitto/config eclipse-mosquitto:2 \
  mosquitto_passwd /mosquitto/config/passwd zigbee2mqtt

# 1883 = the mosquitto user inside the container; Mosquitto 2.x warns about a readable passwd file
sudo chown 1883:1883 /opt/docker/mosquitto/config/passwd
sudo chmod 700 /opt/docker/mosquitto/config/passwd

sudo cut -d: -f1 /opt/docker/mosquitto/config/passwd   # lists the users only
```

Adding a user leaves a `passwd.backup.*` file next to it. Mosquitto doesn't read it, so delete it.

## 3. The Compose file (Dockhand stack `mqtt`)

```yaml
services:
  mosquitto:
    container_name: mosquitto
    image: eclipse-mosquitto:2
    restart: unless-stopped
    ports:
      - "1883:1883"
    volumes:
      - /opt/docker/mosquitto/config:/mosquitto/config
      - /opt/docker/mosquitto/data:/mosquitto/data
    environment:
      - TZ=Europe/Kyiv
    logging:
      driver: json-file
      options: {max-size: "10m", max-file: "3"}

  zigbee2mqtt:
    container_name: zigbee2mqtt
    image: ghcr.io/koenkk/zigbee2mqtt:latest
    restart: unless-stopped
    depends_on:
      - mosquitto
    ports:
      - "8099:8080"
    volumes:
      - /opt/docker/zigbee2mqtt/data:/app/data
    environment:
      - TZ=Europe/Kyiv
    stop_grace_period: 1m
    logging:
      driver: json-file
      options: {max-size: "10m", max-file: "3"}
```

- `eclipse-mosquitto:2` and not `latest`, on purpose: it follows every 2.x fix, but a future 3.0 doesn't arrive by
  itself. The 1.x → 2.0 upgrade changed defaults and broke setups. Zigbee2MQTT stays on `latest` for new devices.
- Docker logs are capped at 3 × 10 MB per container.

Deploy. Then check:
- Mosquitto's log shows `running mosquitto as user: mosquitto`, with no `passwd` errors.
- From another machine, `nc -z 192.168.1.11 1883` succeeds.

**If the coordinator isn't set up yet, stop `zigbee2mqtt` right after deploying.**
- Without the coordinator, Zigbee2MQTT exits with `connect EHOSTUNREACH 192.168.10.2:6638`, and Docker restarts it
  endlessly.
- Its first successful start also creates the Zigbee network on the coordinator, which should happen on the final
  firmware.
- A manual stop survives reboots (`unless-stopped`). A **redeploy** of the stack starts it again.

## 4. Home Assistant: MQTT integration

`http://192.168.1.11:8123/config/integrations/dashboard` → Add integration → **MQTT**:

- Broker `127.0.0.1`, port `1883`
- Username `homeassistant`, its Mosquitto password

No restart needed. The entry should read "loaded".

## 5. Coordinator (SLZB-06MG26U)

**Connect:**
- Ethernet to the router port set to IoT. The port is 10/100 only, so UniFi shows "100 FDX". That's normal, and
  Zigbee needs at most 250 kbit/s.
- Power from a USB-A port on the power station (Bluetti EB3A), with a USB-A → USB-C cable. It draws about 1 W.

**Open its web page** from a laptop on the **IoT Wi-Fi**: `http://192.168.10.2`. If it doesn't open, check "Client
Device Isolation" on that Wi-Fi. No firewall rule for the main LAN is needed: the page is needed only for setup and
the occasional update.

**Keep `zigbee2mqtt` stopped during all of the following.**

### Firmware (Settings)

1. **SLZB-OS update (OTA):** flash the latest stable (**v3.4.8** here). Each image is complete: no need to install
   the versions in between, unless the release notes say so. Wait for the reboot and check the version.
2. **EFR32MG26 radio OTA:** flash **Zigbee Coordinator**, the stable one (**20251223** here; factory was
   20240602).
   - Not the *Dev firmware* one (20261208 was offered).
   - Not *Zigbee Router*: that's for using the device as a range extender.
   - Not *Matter-over-Thread*: different protocol.
   - **"Clear NVM memory": on for this first flash.** No network existed yet, so nothing was lost.
3. Don't unplug anything while flashing. Check the radio revision afterwards.
4. **Zigbee automatic update: off.** A radio flash takes the network down. Unattended at 03:00, during a power cut
   or with nobody watching, it can fail without anyone noticing, and it skips the backup.

### Settings checked (left as is, unless noted)

| Page | Setting | Value |
|---|---|---|
| Mode | Radio mode | **Zigbee Coordinator** (not Hub (beta): that runs its own Zigbee stack instead of Zigbee2MQTT) |
| Mode / Z2M and ZHA | Socket port / serial speed | **6638 / 115200** |
| Z2M and ZHA | Hardware flow control (RTS/CTS) | off (only if the firmware release notes confirm support) |
| Z2M and ZHA | Advanced socket options | both off |
| Z2M and ZHA | IEEE address change | not touched (only for migrating from an old coordinator) |
| Z2M and ZHA | Config generator's `transmit_power: 20` | **not used**. Battery sensors answer weakly anyway; add later if the 2nd floor is patchy (one line, restart, no re-pairing) |
| Network | Ethernet DHCP | **on**. The fixed IP comes from UniFi; DNS comes from DHCP (the Pi-holes). The 8.8.8.8 fields are only for static mode |
| Network | Wi-Fi client / AP | off |
| MQTT | Enable MQTT | **off** (that's for Hub mode / device status; Zigbee2MQTT does MQTT) |
| VPN, DDNS | | **off** (for remote coordinators; port 6638 has no password, never expose it) |
| General | Device name | **Xenomorph-Hive** → mDNS `Xenomorph-Hive.local` (works inside the IoT network only) |
| General | Temperature sensor calibration | not needed (the chip's own temperature, not Zigbee sensors) |
| General | Analytics sharing | the user's choice |

### Security

| Setting | Value |
|---|---|
| Enable web server authentication | **on**, own login and password |
| Enable IP whitelist for socket | **on**, `192.168.1.11` (Patna) only. **The most important one:** the socket has no password |
| Activate password for Fallback Wi-Fi AP | **on**, strong password |
| Disable web server when socket is connected | off (it would lock you out permanently) |
| IP whitelist for OTBR REST API | off (Thread, unused) |

### Channel energy scan

Settings → Z2M and ZHA → *[EFR32MG26] Zigbee channel energy* → **Zigbee Scan** / **Zigbee + Wi-Fi**. It measures
each channel from the coordinator's own spot. **It breaks a running Zigbee2MQTT connection:** run it only while
`zigbee2mqtt` is stopped, ideally before the first start, while the channel can still change freely.

## 6. First start of Zigbee2MQTT

Start the `zigbee2mqtt` **container** in Dockhand (Start, not a stack redeploy).

With `log_level: warning`, a clean start prints **nothing** after "Starting Zigbee2MQTT without watchdog". Check
instead:
- HA has a new device **"Zigbee2MQTT Bridge"**, with `binary_sensor.zigbee2mqtt_bridge_connection_state` **on**.
  That proves the coordinator connection and the `zigbee2mqtt` Mosquitto login.
- `http://192.168.1.11:8099` opens (token). Settings → About: coordinator EmberZNet, version and IEEE.
- The coordinator's dashboard: **Socket connected: Yes**.

Then copy the rewritten `configuration.yaml` for your notes, without the keys (command in section 1).

## Backup

**`/opt/docker/zigbee2mqtt/data` is the one thing that can't be rebuilt.** It holds:
- the network key (`configuration.yaml`) and `coordinator_backup.json`;
- the paired-device list (`database.db`);
- device names and settings.

Losing it means pairing every device again. Mosquitto's folders can be rebuilt; only `passwd` is worth keeping.

By hand, to the Mac:

```bash
ssh ash@192.168.1.11 'sudo tar czf - -C /opt/docker zigbee2mqtt/data mosquitto/config' > ~/zigbee2mqtt-data-$(date +%F).tgz
```

The archive contains the network key: keep it private.

**When:**
- Daily, automatically, together with HA's backups, off Patna (planned: to **prometheus**).
- Until that's automated: by hand after every pairing session, rename or settings change.
- **Always before any radio firmware update.**

## Later radio firmware updates

1. Back up `/opt/docker/zigbee2mqtt/data` first.
2. Do it in the day, with mains power on.
3. **Clear NVM memory**:
   - **On:** Zigbee2MQTT rebuilds the network from `coordinator_backup.json` on the next start. This depends on
     that backup being current.
   - **Off:** acceptable for an update of the same firmware type.
4. SLZB-OS v3.4.8+ stops the socket during a radio flash, so Zigbee2MQTT doesn't talk to the radio mid-flash.

## Moving the stack to another host (e.g. back to the NAS, COVENANT `192.168.1.100`)

- Add the new host's IP to the coordinator's **socket IP whitelist**.
- Add it to the source of the UniFi rule **"Allow HA → IoT"**.
- Move `/opt/docker/zigbee2mqtt/data` with the server's own `configuration.yaml` (the one with the keys).

## Update flow

In Dockhand: open the `mqtt` stack → pull / redeploy. Or over SSH, in the stack's directory:

```bash
sudo docker compose pull
sudo docker compose up -d
```

Back up `zigbee2mqtt/data` before a Zigbee2MQTT update with a new major version.
