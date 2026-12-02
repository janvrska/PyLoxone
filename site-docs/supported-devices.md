# Supported devices

This page lists the Loxone control types and the Home Assistant entities they become.

| Status | Meaning |
|---|---|
| ✅ Supported | Works as described by the Loxone documentation |
| 🟡 Partial | Works for the common use cases; some functions are missing (see Notes) |
| ❌ Not supported | No entity is created |

If your control is missing or only partly supported, please open a [feature request](https://github.com/JoDehli/PyLoxone/issues).

## Lighting

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `LightControllerV2` | `light`, `switch` | 🟡 Partial | Moods are exposed as light effects, plus master brightness. Sub-controls (dimmers, color pickers, switches) are created but **disabled by default**. Favorite and additional moods are not used. |
| `Dimmer`, `EIBDimmer` | `light` | ✅ Supported | |
| `ColorPickerV2` | `light` | 🟡 Partial | HSV and color temperature work as a sub-control. Sequences and favorites are missing. |

## Blinds, windows and gates

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `Jalousie` | `cover` | ✅ Supported | |
| `Window` | `cover` | ✅ Supported | Includes the partially open (ventilation) position as the `loxone.window_slightly_open` service. |
| `Gate` | `cover` | ✅ Supported | |
| `WindowMonitor` | `binary_sensor`, `sensor` | ✅ Supported | |

## Switches and inputs

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `Switch` | `switch` | ✅ Supported | |
| `TimedSwitch` | `switch` | ✅ Supported | Turning on sends a pulse. |
| `Pushbutton` | `button` | ✅ Supported | Buttons are stateless, see [Known limitations](known-limitations.md). |
| `Slider` | `number` | ✅ Supported | |
| `ValueSelector` | `number` | ✅ Supported | |
| `TextInput` | `text`, `sensor` | ✅ Supported | |
| `Radio` | `select` | ✅ Supported | A locked radio block rejects selections. |

## Sensors

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `InfoOnlyAnalog` | `sensor` | ✅ Supported | Device class is detected from the unit, see [Sensors](sensors.md). |
| `InfoOnlyDigital` | `binary_sensor` | ✅ Supported | Shows `unknown` until the first value arrives. |
| `InfoOnlyText` | `sensor` | ✅ Supported | Also text memory flags once "Use" is ticked in Loxone Config. |
| `TextState` | `sensor` | ✅ Supported | Read-only. State is limited to 255 characters; the full text is in the `text` attribute. |
| `Meter` | `sensor` | ✅ Supported | |
| `PresenceDetector` | `binary_sensor` | ✅ Supported | |
| `SmokeAlarm` | `binary_sensor` | ✅ Supported | Read-only; mute and confirm commands are not available. |

## Climate and ventilation

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `IRoomControllerV2` | `climate`, `switch`, `sensor` | 🟡 Partial | |
| `IRoomController` | `climate` | 🟡 Partial | Timer commands are missing. |
| `AcControl` | `climate` | 🟡 Partial | |
| `ClimateController`, `ClimateControllerUS` | `sensor` | 🟡 Partial | Only the heating/cooling demand is exposed. |
| `Ventilation` | `fan` | 🟡 Partial | Speed and presets plus presence, humidity and air-quality sensors. |

## Security, audio and intercom

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `Alarm` | `alarm_control_panel` | ✅ Supported | |
| `AudioZoneV2` | `media_player` | 🟡 Partial | Play, pause, next, previous and volume. Text-to-speech, favorites and presence are missing. |
| `Intercom` | `switch` | 🟡 Partial | Sub-controls appear as switches; the doorbell is not visible. |
| `IntercomV2` (Gen 2) | `binary_sensor`, `switch`, `button`, `sensor`, `text` | 🟡 Partial | Experimental. Ringing, bell mute, dismiss, outputs, voice replies and diagnostics. No camera or two-way audio yet. Secured Intercoms and outputs get no entities. Output buttons are untested on hardware. See [Intercom Gen 2](intercom-gen2.md). |

## Other

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| Message Center / System Status | `sensor`, repairs | ✅ Supported | See [Message Center and repairs](message-center.md) and the [blueprints](blueprints.md). |
| `AlarmChain` | – | ❌ Not supported | |

## Energy

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `Wallbox2` (Wallbox Gen. 2) | `switch`, `select`, `number`, `binary_sensor` | ✅ Supported | Charging allow switch, charging mode, manual charging limit in kW, and connected / charging / load shedding / phase switching sensors. The kW range was verified on an 11 kW Wallbox Gen. 2 only. |
| `LoadManager` (Load Manager) | `sensor`, `binary_sensor` | ✅ Supported | Read-only. Current (or average, in the peak modes), available, maximum and maximum technical power in kW, named after the configured mode like in the Loxone app, the number of locked loads (with their names as an attribute), maximum power exceeded, and per load: locked and active (loads with a status input). Undocumented states (available peak power, reduced analog loads) are disabled by default. |

## Timers, central objects and other blocks

| Loxone control | Home Assistant | Status | Notes |
|---|---|---|---|
| `CentralLightController` | `sensor`, `button` | 🟡 Partial | The sensor shows the number of member controls and lists them; on and off are buttons. Commands not verified on hardware. |
| `Hourcounter` | `sensor`, `binary_sensor`, `button` | ✅ Supported | *Reset All* is disabled by default. |
| `PulseAt` | `binary_sensor`, `sensor`, `number`, `button`, `time` | 🟡 Partial | The pulse type and the one-time pulse are read-only. Commands not verified on hardware. |
| `Daytimer` | `sensor`, `button` | 🟡 Partial | Overrides are the services `loxone.daytimer_start_override` and `loxone.daytimer_stop_override`. The schedule is not shown. |
| `Application`, `MsShortcut`, `SystemScheme` | `sensor` | ✅ Supported | Information from the structure file only; these types have no states. |
| `AlarmClock` | `sensor`, `binary_sensor`, `button`, `number`, `select`, `switch` | 🟡 Partial | Commands not verified on hardware. |
| `CentralJalousie`, `CentralGate`, `CentralWindow` | `cover`, `button` | 🟡 Partial | No position; commands go to all members. Commands not verified on hardware. |
| `CentralAlarm`, `CentralAudioZone`, `CentralPresence` | `sensor`, `button` | 🟡 Partial | The sensor lists the members; `CentralPresence` has no buttons. Commands not verified on hardware. |
| `EnergyManager`, `EnergyManager2` | `sensor`, `switch` / `select`, `number`, `button` | 🟡 Partial | Commands not verified on hardware. |
| `EnergyFlowMonitor` | `sensor` | 🟡 Partial | Read-only. |
| `Sequential` | `select` | 🟡 Partial | Commands not verified on hardware. |
| `StatusMonitor` | `sensor` | ✅ Supported | Read-only. |
| `MailBox` | `binary_sensor`, `sensor`, `button`, `number` | 🟡 Partial | Commands not verified on hardware. |
| `UpDownDigital`, `LeftRightDigital` | `button` | 🟡 Partial | Commands not verified on hardware. |
| `UpDownAnalog`, `LeftRightAnalog` | `number` | 🟡 Partial | Commands not verified on hardware. |
| `Remote` | `remote` | 🟡 Partial | Modes are activities, buttons go through `remote.send_command`. Commands not verified on hardware. |
| `SteakThermo` | `sensor`, `binary_sensor`, `number`, `switch`, `button`, `select` | 🟡 Partial | Commands not verified on hardware. |
| `LightController` (V1) | `light`, `button` | 🟡 Partial | Scenes are light effects; includes its sub-controls (also the old `ColorPicker`). Commands not verified on hardware. |
| `LightsceneRGB` | `light` | 🟡 Partial | Scenes are light effects; a plain turn-on restores the last scene; the color is read-only. |

!!! tip "Unsupported control?"
    You can still send commands to any control with the websocket direct command service. See [Advanced usage](advanced.md).
