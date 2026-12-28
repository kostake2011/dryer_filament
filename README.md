# Klipper Filament Dryer

**English** | [Русский](README.ru.md)

Klipper config for a single-chamber filament dryer and a custom web dashboard to use instead of Mainsail. The dashboard, config comments and messages are in Russian.

![Web dashboard](docs/screenshot.png)

> **Warning.**  
> The heater may run on mains voltage. Always fit hardware thermal protection: software checks do not replace it. The config has been bench tested.

## Features

- Presets, plus one-off temperature and time changes before a run.
- Self-adjusting heater offset above the chamber temperature.
- Timed venting: 30 seconds every 30 minutes.
- Drying time counts from Start.
- Start is refused if the chamber is more than 5 °C above the target.
- Web dashboard: status, graphs, controls, config editor, console, logs.

| Preset | °C | Minutes |
|--------|----|---------|
| PLA    | 50 | 180     |
| PETG   | 60 | 240     |
| TPU    | 60 | 300     |
| ABS    | 65 | 240     |
| PA     | 80 | 480     |

### Faults (heating is switched off)

| Code              | Condition                                                      |
|-------------------|----------------------------------------------------------------|
| `air_overheat`    | chamber more than 5 °C above target (damper opens)             |
| `warmup_timeout`  | target not reached within an hour                              |
| `no_air_rise`     | more than 5 °C below target and less than 3 °C rise in 10 min  |
| `air_drop`        | after reaching target, more than 10 °C below it for over 5 min |

### LEDs

Green: ready · orange: drying · blue: cooling · red: fault.

## Hardware

RP2040 (Klipper MCU over UART), Orange Pi Zero 3 host, SHT3X sensor, heater thermistor, fan, damper servo, 4 LEDs.

| Signal     | Pin                          |
|------------|------------------------------|
| Thermistor | gpio26                       |
| Heater     | gpio9                        |
| Fan        | gpio10                       |
| Servo      | gpio11                       |
| LEDs       | gpio25                       |
| SHT3X      | bus i2c0f, address 68 (0x44) |

## Installation

Requires Klipper, Moonraker and Mainsail.

```bash
git clone https://github.com/kostake2011/dryer_filament.git
cd dryer_filament
```

### Config

Back up your `printer.cfg`, then copy over the settings from `config/printer.cfg`. Check `serial`, pins, thermistor, PID and damper angles against your hardware. Then run `FIRMWARE_RESTART`.

### Make the dashboard the main page

```bash
cp web/dryer.html ~/mainsail/dryer.html
sudo sed -i 's/^\(\s*index\s\+\)index.html;/\1dryer.html index.html;/' /etc/nginx/sites-enabled/mainsail
sudo nginx -t && sudo systemctl reload nginx
```

The dashboard opens at `http://HOST_IP/`, Mainsail stays at `http://HOST_IP/index.html`.

To keep a Mainsail update from deleting the dashboard, add this to the `[update_manager mainsail]` section of `moonraker.conf`:

```ini
persistent_files:
  dryer.html
```

Do not expose the dashboard to the internet: it controls heating and can edit configs.

## Commands

```
DRY_START PRESET=PLA
DRY_START PRESET=PLA TIME=360
DRY_START TEMP=60 TIME=240
DRY_STOP
DRY_DAMPER OPEN=1
```

## Tuning

Presets, delta, venting intervals, damper angles and fault thresholds are set in `[gcode_macro _DRY_CFG]`. `air_offset` (currently 5 °C) corrects the chamber sensor; tune it against a reference thermometer.

## License

[GPL-3.0-or-later](LICENSE).

This is a modified single-chamber Klipper setup based on [iDryer Unit](https://github.com/pavluchenkor/iDryer-Unit) by Ruslan Pavluchenko.  
See [NOTICE](NOTICE) for full attribution and license details.

The name "iDryer" is a trademark and is **not** used by this project.
