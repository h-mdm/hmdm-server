# Mosquitto broker for Headwind (P3.5)

## Why
Headwind's built-in MQTT broker keeps waiting messages in memory only. If the server restarts while a device is offline, push commands for that device (reboot, lock, etc.) are lost. Mosquitto saves them to disk and delivers them when the device reconnects.

Settings changes don't need this: they are stored in the database and the agent fetches them on reconnect.

## Setup
Run these from the folder that holds Headwind's `docker-compose` file, after copying `config/` there as `mqtt/config/`.

**1. Create the logins** (replace the two values):
- `<DEVICE_PASSWORD>` = SHA-1 of `hmdm` + Headwind's shared secret (`hash.secret` / `SHARED_SECRET`), uppercase hex:
  `echo -n "hmdm<SHARED_SECRET>" | sha1sum | cut -d' ' -f1 | tr a-f A-F`
- `<ADMIN_PASSWORD>` = a new strong password (do not use Headwind's public default)

The commands below put the passwords in your shell history; clear it afterwards (`history -c`) or run them with a leading space if your shell ignores those.

```bash
mkdir -p mqtt/data
docker run --rm -v ./mqtt:/mosquitto eclipse-mosquitto:2 sh -c 'touch /mosquitto/config/passwd && mosquitto_passwd -b /mosquitto/config/passwd hmdm <DEVICE_PASSWORD> && mosquitto_passwd -b /mosquitto/config/passwd admin <ADMIN_PASSWORD> && chmod 0700 /mosquitto/config/passwd /mosquitto/config/acl && chown -R mosquitto:mosquitto /mosquitto/config'
docker run --rm -v ./mqtt/data:/d eclipse-mosquitto:2 chown mosquitto:mosquitto /d
```

**2. Add the service to docker-compose** and move port 31000 from `hmdm` to Mosquitto (devices always connect on 31000):

```yaml
  mosquitto:
    image: eclipse-mosquitto:2
    ports:
      - 31000:1883
    volumes:
      - ./mqtt/config:/mosquitto/config
      - ./mqtt/data:/mosquitto/data
```
In the `hmdm` service: remove `31000:31000` from `ports` and add `mosquitto` under `depends_on`.
`mqtt/data` must be on permanent storage, otherwise saved messages are lost anyway.

**3. Point Headwind at Mosquitto.** In Headwind's `ROOT.xml`, replace the `mqtt.server.uri` line with:
```xml
<Parameter name="mqtt.server.uri" value="mosquitto:1883"/>
<Parameter name="mqtt.external" value="1"/>
<Parameter name="mqtt.admin.password" value="<ADMIN_PASSWORD>"/>
```
Keep `mqtt.auth` set to `1`.

## Check
- Headwind log: `MQTT service not started, use external MQTT server mosquitto:1883`
- Mosquitto log: one client as `HMDMServer` (user `admin`) and one per device (user `hmdm`)

## Test (passed locally on 2026-12-10)
1. Put a device in airplane mode.
2. In the panel, send a `reboot` push to it.
3. `docker compose down`, then `docker compose up -d`.
4. Mosquitto log shows `Restored 1 client messages`.
5. Turn airplane mode off: the device reboots within seconds.