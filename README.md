# ESPHome Range Hood Controller

Smart control for a range hood with a **2-speed fan** and a **2-level light**, using an ESP8266 or ESP32, a 4-channel relay board and two on-off-on DPDT switches. It shows up in Home Assistant as a fan with two speeds and a dimmable light, and the physical switches keep working.

> **Warning:** this project switches mains voltage. If you are not comfortable and qualified working with line voltage, have an electrician do that part. See [Safety](#safety).

## Features

- Fan with **low / high** speed and off, exposed as a 2-speed fan in Home Assistant
- Light with **low / high** level and off, exposed as a dimmer (up to 50% = low, above 50% = high)
- Physical **on-off-on DPDT switches** for fan and light, kept in sync with Home Assistant
- Software **interlocks** so both taps of the motor (and both light levels) are never energized together
- Relays default to **off** on boot, power loss or crash (COM/NO wiring)
- Local API, OTA updates and a fallback Wi-Fi access point

## Repository contents

| File | Description |
|---|---|
| `range-hood-esp8266.yaml` | ESPHome config for ESP8266 (D1 mini pinout) |
| `range-hood.yaml` | ESPHome config for ESP32 (`esp32dev`) |
| `range-hood-wiring.svg` | Wiring diagram (control side and mains side), ESP8266 pins |

Both configs pass `esphome config` validation. They have not been tested on real hardware by the author of this README, so test with the mains side disconnected first (see [First power-up](#first-power-up)).

## Hardware

- ESP8266 board (D1 mini or NodeMCU) **or** ESP32 dev board
- 4-channel **active-low (low-level trigger)** relay board, opto-isolated, relays rated for your motor's inrush current
- 2x **DPDT on-off-on** switches (center off), one pole used per switch
- Isolated 5V supply, 1 A or more (a Hi-Link style module works)
- 470 to 1000 µF electrolytic capacitor across 5V and GND
- Enclosure, fuse for the hot feed, suitable wire and connectors

Assumed motor: shared neutral, separate low and high taps, built-in run capacitor. Other winding layouts need a different wiring plan.

## Wiring

See `range-hood-wiring.svg` for the full diagram.

### Pin map: ESP8266 (D1 mini)

| Function | Board label | GPIO | Connects to |
|---|---|---|---|
| Fan low | D7 | 13 | Relay IN1 |
| Fan high | D0 | 16 | Relay IN2 |
| Light low | D3 | 0 | Relay IN3 |
| Light high | D4 | 2 | Relay IN4 |
| Fan switch up | D1 | 5 | Fan switch, up throw |
| Fan switch down | D2 | 4 | Fan switch, down throw |
| Light switch up | D5 | 14 | Light switch, up throw |
| Light switch down | D6 | 12 | Light switch, down throw |

### Pin map: ESP32

| Function | GPIO | Connects to |
|---|---|---|
| Fan low | 16 | Relay IN1 |
| Fan high | 17 | Relay IN2 |
| Light low | 18 | Relay IN3 |
| Light high | 19 | Relay IN4 |
| Fan switch up | 25 | Fan switch, up throw |
| Fan switch down | 26 | Fan switch, down throw |
| Light switch up | 27 | Light switch, up throw |
| Light switch down | 32 | Light switch, down throw |

### Switches

Each DPDT switch uses **one pole**: the pole's common goes to GND, and its two throws go to the up and down GPIOs. Leave the second pole unconnected. Check the terminals with a multimeter in continuity mode. These contacts must never carry mains voltage.

| Switch position | Result |
|---|---|
| Up | High |
| Center | Off |
| Down | Low |

The switch is a command, not a state readout. If you change something from Home Assistant, the switch can end up in a different position than the actual state until you move it.

### Mains side

- Jumper mains hot (L) to the **COM** terminal of all four relays
- Relay **NO** terminals go to: motor low tap, motor high tap, light low, light high
- Neutral goes straight to the motor and light, not through a relay
- Fuse the hot feed and put everything in an enclosure

### Power

- Run 5V and GND from the isolated supply to both the ESP board and the relay board VCC/GND
- Common ground between ESP, relay board and supply
- Add the capacitor across 5V and GND near the boards
- The relay coils draw from the 5V supply, not from the ESP's 3.3V regulator
- Don't power the relay board from a computer USB port while flashing; flash with the relay board disconnected

### Relay board settings

Set the trigger jumper (if present) to **L** (low-level trigger). The configs use `inverted: true` on the relay pins. If your board triggers on HIGH, remove `inverted: true` from the four relay pins.

### ESP8266 boot notes

The ESP8266 has few usable GPIOs, so this build uses GPIO0 and GPIO2 (boot strapping pins that must be high at power-up) for relay outputs. This works with active-low relay inputs, but if the board won't boot or flash, unplug relay inputs IN3 and IN4 while flashing. GPIO16 (D0) has no pull-up or interrupts, so it is only used as an output. ESP8266 pins are 3.3V only.

## Setup

1. Install [ESPHome](https://esphome.io/guides/installing_esphome.html) (Home Assistant add-on, or `pip install esphome`).
2. Copy the YAML for your board into your ESPHome config folder.
3. Create a `secrets.yaml` next to it:

   ```yaml
   wifi_ssid: "your-wifi"
   wifi_password: "your-wifi-password"
   ap_password: "fallback-ap-password"
   api_key: "<output of: openssl rand -base64 32>"
   ota_password: "your-ota-password"
   ```

4. Adjust `board:` (for example `nodemcuv2` for a NodeMCU), pins and `inverted:` if your hardware differs.
5. Flash over USB the first time, with the relay board disconnected:

   ```bash
   esphome run range-hood-esp8266.yaml
   ```

6. Adopt the device in Home Assistant (Settings, Devices and services). It appears as **Range Hood Fan** and **Range Hood Light**.

Later updates can be done over the air.

### First power-up

1. Power the relay board with the **mains side disconnected**.
2. Turn the fan on from Home Assistant at low speed. You should hear exactly one relay click. Then high speed: a different relay clicks.
3. Repeat for the light.
4. If relays click on at boot or the logic is reversed, the trigger polarity is wrong (see [Relay board settings](#relay-board-settings)).
5. Test the physical switches. Up gives high, center gives off, down gives low.
6. Only then connect the mains side.

## How it works

- `switch` (gpio) entities drive the four relays. `interlock` groups pair low/high so they never close together, with a short wait between changes.
- Two `template` outputs map the fan and light level onto the relays: 0 is off, up to 0.5 is the low relay, above 0.5 is the high relay.
- The `fan` (speed, `speed_count: 2`) and `light` (monochromatic) entities sit on top of those outputs. The light uses `gamma_correct: 1.0` so 50% is low and 100% is high.
- `binary_sensor` entries read the DPDT contacts and call the same fan and light entities, so the physical switches and Home Assistant stay in sync.
- At boot the fan and light start off, then jump to wherever the physical switch is sitting.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| All relays click on at boot | Wrong trigger polarity; check the H/L jumper and `inverted:` |
| ESP resets when a relay clicks | Supply too small or no capacitor; use 1 A or more and add 470 to 1000 µF |
| Relays don't switch | No common ground, or relay board VCC not at 5V |
| ESP8266 won't boot or flash | IN3/IN4 on GPIO0/GPIO2 pulling pins low; unplug them while flashing |
| Fan or light switches to the wrong level | Light missing `gamma_correct: 1.0`, or the up/down throws are swapped |
| Switch position doesn't match state | Expected after a change from Home Assistant; move the switch to re-sync |

## Safety

- This project involves **line voltage**. Mistakes can cause fire, shock or death.
- Never connect anything at mains level to a GPIO. Switch contacts must be dry.
- Never energize both motor taps at the same time. The software interlock does not protect against a welded relay contact.
- Use relays rated for the motor's inrush current, or use contactors.
- Power the ESP from an isolated 5V supply, fuse the hot feed and use an enclosure.
- Disconnect power at the breaker before working on the hood.
- Follow your local electrical code.

## License

Add the license of your choice (for example MIT) as a `LICENSE` file.
