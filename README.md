# OpenTherm Thermostat for Wemos D1 Mini ESP32

_NOTE_: This project uses the OpenTherm shield and starts from the example PID-based implementation from [DIYLESS](https://diyless.com).

## Secrets management

Use a `secrets.h` header file in the Sketch directory to pass the WiFi SSID and password secrets. For example:

```cpp
#ifndef SECRETS_H
#define SECRETS_H

#define WIFI_SSID "MyWiFi"
#define WIFI_PASSWORD "MyPassword"

#endif
```

## Room temperature input

The thermostat has no sensor of its own. The room temperature must be pushed over HTTP (for example by Home Assistant):

```sh
curl -X POST -d "value=20.5" http://thermostat.local/room_temperature
```

Values must be numeric and within -10 to 40 °C; anything else is rejected with `400`.

**Failsafe:** if no room temperature arrives for 30 minutes (and after every boot, until the first one arrives), the thermostat stops requesting central heating and holds the PID in reset. `/metrics` exposes `failsafe`, `ch_active` and `room_temperature_age_seconds`. The sender therefore needs to push at least every 30 minutes, even when the value hasn't changed.

## HTTP endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Web UI |
| `/metrics` | Prometheus-style metrics |
| `/room_temperature` | Set current room temperature (`value=<°C>`) |
| `/room_setpoint` | Set target room temperature (`value=<°C>`, clamped to 0–30) |
| `/status` | Set mode bitmask (`value=<0-255>`; bit 0 = CH enabled, bit 2 = cooling) |
| `/hysteresis` | Toggle hysteresis on/off |
| `/reset` | Reset PID state |
| `/ch_temp` | Set boiler water setpoint manually (overwritten by the PID on its next step) |
| `/msg` | Send a raw OpenTherm message (debug) |
