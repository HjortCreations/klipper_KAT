# KAT – Klipper Automation Toolkit

KAT is a macro and workflow toolkit for Klipper and Kalico.

The goal is not to replace your printer configuration. Your `printer.cfg` should still describe what the machine is: motors, heaters, probes, fans, sensors, kinematics, limits, and hardware-specific behavior.

KAT defines how the machine is used.

```text
printer.cfg = what the machine is
KAT         = how the machine is operated
```

Firmware gives us the possibilities. KAT should be the standardized way we use them.

---

## What KAT is

KAT is an operating layer for Klipper/Kalico printers.

It is designed to make common printer workflows more consistent, reusable, and easier to maintain across different machines and printer configurations.

KAT focuses on:

- START_PRINT
- END_PRINT
- PAUSE / RESUME / CANCEL_PRINT
- safe parking and movement helpers
- material-aware print preparation
- optional persistent print Z compensation after probe calibration
- filter and exhaust helpers
- prime and wipe helpers
- resonance and input shaper graph tooling
- clear console feedback when features are missing or skipped

KAT should orchestrate existing Klipper/Kalico features, not replace the printer's hardware configuration.

---

## Installation

Clone the Git repository directly as the `KAT` config folder. This gives Klipper a clean include path and still allows KAT to be updated through Git or Moonraker.

### 1. Clone KAT

SSH into the printer host and run:

```bash
cd ~/printer_data/config
git clone https://github.com/HjortCreations/klipper_KAT.git KAT
```

Expected layout:

```text
~/printer_data/config/
├─ printer.cfg
└─ KAT/
   ├─ README.md
   ├─ include_example.cfg
   ├─ moonraker_example.cfg
   ├─ core_features.cfg
   ├─ klipper_features.cfg
   ├─ variables.cfg
   ├─ about.cfg
   ├─ temperature_control.cfg
   ├─ kat_helpers.cfg
   ├─ fan_control.cfg
   ├─ prime.cfg
   ├─ start_print.cfg
   ├─ end_print.cfg
   ├─ pause_resume.cfg
   ├─ advanced_features.cfg
   ├─ resonance_tools.cfg
   └─ scripts/
```

### 2. Include KAT in `printer.cfg`

Add this single line to your existing `printer.cfg`:

```ini
[include KAT/core_features.cfg]
```

Restart Klipper.

### 3. Configure slicer start and end G-code

KAT provides both `START_PRINT` and `END_PRINT`. Add the calls below to your slicer's **printer profile** so every sliced file runs KAT's preparation and shutdown flows.

Open the start/end G-code settings:

- **OrcaSlicer:** Printer settings → Machine G-code → **Machine start G-code** / **Machine end G-code**.
- **PrusaSlicer:** Printer Settings → Custom G-code → **Start G-code** / **End G-code**.

Enable **relative extrusion** in the printer profile; KAT uses `M83` during print preparation.

#### Start G-code

For OrcaSlicer or PrusaSlicer, paste this into the **start G-code** field:

```gcode
START_PRINT EXTRUDER_TEMP=[first_layer_temperature] BED_TEMP=[first_layer_bed_temperature] MATERIAL=[filament_type]
```

The slicer replaces the placeholders with the first-layer nozzle temperature, first-layer bed temperature, and material from the selected filament profile. Other slicers need their own placeholder syntax; keep the KAT parameter names shown above. See the [OrcaSlicer placeholder reference](https://github.com/OrcaSlicer/OrcaSlicer/wiki/built_in_placeholders_variables) and [PrusaSlicer macro reference](https://help.prusa3d.com/article/macros_1775).

`START_PRINT` handles heating, optional heat soak, homing, available gantry leveling, Z homing, bed mesh, and priming according to the printer configuration and KAT settings. Replace the old start routine so these steps run once through KAT.

#### End G-code

Paste this into the **end G-code** field:

```gcode
END_PRINT
```

`END_PRINT` takes no slicer parameters. It waits for queued moves, retracts if the nozzle can extrude, turns off the nozzle and configured bed heater, moves Z to the configured end height, parks, stops cooling/filter/exhaust fans, and resets KAT pause state and standby timeout. Replace the old end routine with this call so retract and parking moves run once through KAT.

Normal completion uses `END_PRINT`. Canceling uses KAT's existing `CANCEL_PRINT`, which reuses the end flow. KAT also connects file-print errors to `CANCEL_PRINT` through its `[virtual_sdcard]` configuration.

Save the printer profile and re-slice a model. Check the exported G-code for one `START_PRINT` call with resolved values at the start and one `END_PRINT` call at the end. Check for any heating or movement commands still added by the slicer that would repeat KAT's preparation or shutdown steps.

#### START_PRINT parameters and optional settings

| Parameter | Purpose | When omitted |
| --- | --- | --- |
| `EXTRUDER_TEMP` | First-layer nozzle temperature in °C; send from the slicer. | `220` °C |
| `BED_TEMP` | First-layer bed temperature in °C; send from the slicer. | `60` °C |
| `MATERIAL` | Material type, such as `PLA`, `PETG`, `ABS`, or `ASA`; send from the slicer. | `variable_default_material` (default `PLA`) |
| `PREHEAT_MINUTES` | Extra heat soak after the bed reaches its target, in minutes. | `variable_start_preheat_minutes` (default `0`) |
| `SKEW_PROFILE` | Saved skew profile to load for print moves; requires `[skew_correction]`. | `variable_start_skew_profile` (default empty) |
| `EXTRUDER_TEMP_OTHER` | Other-layer nozzle temperature stored for tooling/telemetry; it does not schedule a temperature change. | Same as `EXTRUDER_TEMP` |

Always send the temperatures for the selected filament. The fallback values are built into the macro and may not suit your material. The slicer controls temperature changes for later layers.

For an extra ten-minute heat soak and a calibrated skew profile, use this **instead of** the basic start line:

```gcode
START_PRINT EXTRUDER_TEMP=[first_layer_temperature] BED_TEMP=[first_layer_bed_temperature] MATERIAL=[filament_type] PREHEAT_MINUTES=10 SKEW_PROFILE=my_skew_profile
```

Replace `my_skew_profile` with your saved profile name, or omit `SKEW_PROFILE` if unused. KAT core does not enable `[skew_correction]`; add it to your printer configuration only when using calibrated skew profiles. KAT clears active skew before homing and loads the selected profile before priming and printing.

For persistent start/end settings, such as heat soak time, skew profile, retract, and park position, put KAT variable overrides in your own `printer.cfg` after the KAT include. See [Configuration philosophy](#configuration-philosophy).

---

## Persistent print Z offset

KAT can save a user first-layer correction and restore it after print-start
calibration, including a new Beacon Contact model. This is **disabled by default**.

After the KAT includes in your own `printer.cfg`, configure:

```ini
[save_variables]
filename: ~/printer_data/config/kat-variables.ini

[gcode_macro KAT]
variable_start_use_saved_z_offset: True
```

Reuse an existing `[save_variables]` section and file if already configured.
Keep machine state outside the KAT checkout. Restart only while idle.

After adjusting a supervised first layer, run `KAT_SAVE_Z_OFFSET` to save the
current total runtime Z offset. `KAT_SHOW_Z_OFFSET` reports saved and active
values. Saving needs no `SAVE_CONFIG` or restart. The next `START_PRINT` clears
the previous runtime correction before calibration and reapplies the saved
absolute value after calibration/mesh and final heating, before priming.

Each printer keeps its own correction; no Herkules value is supplied as a default.
See [Persistent print Z offset](PERSISTENT_Z_OFFSET.md) for explicit-value commands,
limits, custom starts, competing offset sources, disabling and verification.

---

## Experimental Beacon temperature calibration

An optional experiment measures nozzle expansion with two low/high temperature
cycles (150/250 °C by default), using median Beacon Contact samples near the
coordinate-minimum bed corner. The measurement point accounts for travel limits,
usable bed bounds and the Beacon offset, with circular-bed geometry also supported.

It keeps thermal compensation separate from the saved user Z correction.
The native extra must be installed and configured explicitly; it is not part
of the default core installation. No physical trials of this experiment have
been completed yet. See [the experimental guide](experimental/beacon_temperature/README.md)
for installation, a preview with no movement/heating, surface requirements,
home-machine tests and removal.

---

## Updating KAT

If KAT was installed using the recommended Git clone method, it can be updated with:

```bash
cd ~/printer_data/config/KAT
git pull
```

After updating, restart Klipper.

KAT can also be added to Moonraker's update manager. See the `moonraker_example.cfg` file in this repository.

---

## Moonraker update manager

KAT can be added to Moonraker's update manager.

Add this section directly to your `moonraker.conf`:

```ini
[update_manager KAT]
type: git_repo
path: ~/printer_data/config/KAT
origin: https://github.com/HjortCreations/klipper_KAT.git
primary_branch: main
managed_services: klipper
```

Then restart Moonraker:

```bash
sudo systemctl restart moonraker
```

Quick check after restart:

- Open Mainsail/Fluidd and verify `KAT` appears in Update Manager.
- Run `ls ~/printer_data/config/KAT/core_features.cfg` and verify the file exists.

If you prefer, the same block is also available in `moonraker_example.cfg`.


---

## Safe onboarding (test without printing)

Before using KAT in a real print, run these dry tests from the console.

### Phase 0: verify motion motors

With the machine powered but not printing, manually move the axes away from
their end stops and run:

```ini
KAT_TEST_MOTORS
```

KAT discovers every configured `stepper_*` motion section and runs Klipper's
`STEPPER_BUZZ` for each motor, one at a time. To test only a conventional axis
or one exact config section, use:

```ini
KAT_TEST_MOTORS AXIS=X
KAT_TEST_MOTORS AXIS=Z
KAT_TEST_MOTOR STEPPER=stepper_z2
```

The unfiltered command also works with non-Cartesian stepper names such as
`stepper_a`, `stepper_left`, and `stepper_bed`. Extruders and manual steppers
are deliberately excluded. KAT refuses to run these tests while a print is
active or paused.

### Phase 1: cold motion-only test

1. `G28`
2. `PARK_TOOLHEAD POSITION=front_center`
3. `END_PRINT`

### Phase 2: pause/resume behavior test

1. `PAUSE`
2. `RESUME`

Recommended setup for both phases:

- No active print file
- Start with a cold nozzle and no filament loaded
- Keep one hand near emergency stop/power

After Phase 1 and 2 pass, you can run a final heated check if desired.

If any move is not suitable for your machine, override KAT variables in your own `printer.cfg`, especially park positions, margins, pause Z-hop, skew profile, and resume filament check mode.

---

## Core and advanced features

KAT is split into core and advanced features.

### Core features

Core features are loaded by:

```ini
[include KAT/core_features.cfg]
```

Core KAT includes the normal print workflow, helper macros, and capability-aware
diagnostic motor tests.

### Advanced features

Advanced features require `gcode_shell_command`.

Advanced features currently include:

```text
KAT_TEST_SHELL_COMMAND
KAT_RESONANCE_REQUIREMENTS
KAT_TEST_RESONANCES_X
KAT_TEST_RESONANCES_Y
KAT_TEST_RESONANCES_Z
KAT_GENERATE_SHAPER_GRAPHS
KAT_GENERATE_SHAPER_GRAPHS_FROM_CSV
```

To enable advanced features, add this separate line to `printer.cfg`:

```ini
[include KAT/advanced_features.cfg]
```

If Klipper fails to load with an error about `[gcode_shell_command ...]`, install `gcode_shell_command` before enabling advanced features.

Reference:

```text
https://github.com/th33xitus/kiauh/blob/master/docs/gcode_shell_command.md
```

After enabling advanced features and restarting Klipper, test shell command support from the console:

```ini
KAT_TEST_SHELL_COMMAND
```

---

## Requirements

KAT expects a reasonably modern Klipper or Kalico setup.

Core KAT provides and uses common Klipper modules such as:

```ini
[respond]
[pause_resume]
[display_status]
[virtual_sdcard]
[force_move]
[idle_timeout]
[exclude_object]
[gcode_arcs]
```

Advanced features require:

```text
gcode_shell_command
```

Resonance graph generation also requires machine-specific resonance configuration in `printer.cfg`, normally including:

```ini
[resonance_tester]
```

and an accelerometer configuration such as:

```ini
[adxl345]
```

or equivalent.

KAT does not define accelerometers or resonance tester hardware. That remains machine-specific and belongs in `printer.cfg`.

### Resonance graph dependencies

KAT provides the resonance-test and graph-generation workflows, but it does **not** install Kalico/Klipper's optional Python analysis packages. A resonance test can therefore create its CSV file successfully while graph generation still fails.

Before using the graph commands, install the dependencies for the firmware environment. For a standard Kalico or Klipper installation:

```bash
sudo apt update
sudo apt install libatlas-base-dev libopenblas-dev
~/klippy-env/bin/pip install -v numpy matplotlib
```

Then verify that the environment used by Klipper can import the required modules:

```bash
~/klippy-env/bin/python -c "import cffi, numpy, matplotlib"
```

If the Python environment is in another location, use that environment's `pip` and `python` instead. See the firmware documentation for current installation details:

- Kalico: <https://docs.kalico.gg/Measuring_Resonances.html>
- Klipper: <https://www.klipper3d.org/Measuring_Resonances.html>

---

## Recommended machine-specific features

KAT can use these features when available:

```text
[bed_mesh]
[quad_gantry_level]
[z_tilt]
[resonance_tester]
filament sensors
custom nozzle wipe macros
Beacon / TAP / piezo / other probe systems
```

KAT should orchestrate these features, not replace the printer's hardware configuration.

---

## Expected fan and sensor names

Some KAT helpers look for standard names.

### Filter fan

KAT expects the filter fan to be named:

```ini
[fan_generic filter]
```

Used by:

```text
FILTER_ON
FILTER_OFF
START_PRINT / END_PRINT helpers when available
```

### Exhaust fan

KAT expects the exhaust fan to be named:

```ini
[fan_generic exhaust]
```

Used by:

```text
EXHAUST_ON
EXHAUST_OFF
START_PRINT / END_PRINT helpers when available
```

### Filament events

KAT expects filament sensors to call KAT event macros instead of letting the sensor directly pause the printer.

Example runout behavior:

```ini
runout_gcode:
    FILAMENT_RUNOUT
```

Example clog behavior:

```ini
runout_gcode:
    FILAMENT_CLOG
```

See `include_example.cfg` for examples.

---

## What KAT handles

### START_PRINT

For the slicer start and end G-code to paste into your printer profile, see [Configure slicer start and end G-code](#3-configure-slicer-start-and-end-g-code).

KAT provides a capability-aware start flow:

```text
validate/reset saved print Z correction (opt-in)
bed heat and optional heat soak
material state
filter / exhaust behavior
MAYBE_HOME
KAT_LEVEL_GANTRY
KAT_WIPE_BEFORE_Z_HOME
KAT_HOME_Z_AFTER_LEVEL
KAT_BED_MESH
start final nozzle heat without waiting
smart park at the prime position
wait for final nozzle temperature
apply saved print Z correction (opt-in)
prime / wipe
```

Important behavior:

- The bed is prepared early before homing, leveling, probing, and meshing.
- Machines without `[heater_bed]` load normally and receive external-bed prompts instead of M140/M190 errors.
- Print preparation runs at half of `[printer] max_accel` by default, then restores the configured limit before printing.
- QGL or Z Tilt is selected automatically if available.
- Z is always re-homed after QGL/Z Tilt because the reference plane has changed.
- When `[beacon]` is configured, the final Z home uses `G28 Z METHOD=CONTACT CALIBRATE=1`.
- Other probes use normal `G28 Z`, allowing the printer configuration to decide how Z homing works.
- Optional nozzle wipe can be enabled before the final Z home for TAP, piezo, Beacon contact, or other nozzle-based probing systems.
- Final nozzle heating starts immediately after bed meshing. The toolhead parks at the prime position while heating, and waits for the target temperature there before priming.

### PAUSE / RESUME / CANCEL

KAT pause handling is designed for real print recovery:

- Save hotend target temperature.
- Save part cooling fan speed.
- Pause using Klipper's native pause state.
- Retract only when the extruder can actually extrude.
- Use safe Z-hop and named park helpers.
- Restore hotend temperature before resuming motion.
- Restore part cooling fan before resuming motion.
- Restore pause retract if one was applied.
- Return to the captured print position at half of `[printer] max_velocity`, capped at 200 mm/s.
- Check enabled filament switch sensors before resume.
- Avoid automatic load/unload behavior unless the user explicitly configures that behavior.

### END_PRINT

Use `END_PRINT` in the slicer's end G-code field; see [Configure slicer start and end G-code](#3-configure-slicer-start-and-end-g-code).

KAT end print handling uses shared helpers rather than duplicating movement logic:

- Wait for queued moves to finish.
- Retract if possible.
- Turn off the nozzle and configured bed heater.
- Move Z to a safe end-print height.
- Park the toolhead using a named park position.
- Turn off part cooling.
- Handle filter and exhaust helpers.
- Restore idle timeout.
- Clear KAT pause state.
- Clear active skew correction when `[skew_correction]` is configured.

### Resonance and input shaper tooling

When advanced features are enabled, KAT can run resonance tests and generate graphs from the UI/console:

```ini
KAT_GENERATE_SHAPER_GRAPHS                  # X and Y, the default
KAT_GENERATE_SHAPER_GRAPHS AXIS=X
KAT_GENERATE_SHAPER_GRAPHS AXIS=Y
KAT_GENERATE_SHAPER_GRAPHS_FROM_CSV          # graph existing X and Y CSV files
KAT_GENERATE_SHAPER_GRAPHS_FROM_CSV AXIS=X
KAT_TEST_RESONANCES_X
KAT_TEST_RESONANCES_Y
KAT_TEST_RESONANCES_Z
```

`KAT_GENERATE_SHAPER_GRAPHS` is the normal one-click workflow. In Mainsail, its `AXIS` parameter gives the macro a small options arrow; leaving the value empty runs both X and Y. Before a test KAT homes when required, then checks whether the configured `QUAD_GANTRY_LEVEL` or `Z_TILT_ADJUST` has already been applied. If leveling is needed, KAT runs it and re-homes Z because leveling changes the physical reference plane. Set `variable_resonance_use_gantry_level: 0` in `KAT/variables.cfg` only when you deliberately want to skip that preparation.

Expected output location:

```text
~/printer_data/config/input_shaper/
```

After each graph KAT prints the graph's full Moonraker file URL in the console. Mainsail renders that URL as a clickable link, opening the PNG in the browser. For an unusual network or reverse-proxy setup, set the `KAT_GRAPH_URL_BASE` environment variable for the Klipper service to the public base URL used to access the printer.

Graph generation is deliberately kept low-priority and limited to one numerical-computation thread. This protects Klipper's real-time MCU communication on Raspberry Pi hosts, where a multi-core NumPy calculation can otherwise trigger `Timer too close`. The defaults are `KAT_GRAPH_NICE=19` and `KAT_GRAPH_MAX_THREADS=1`; only override them on a host with known CPU headroom.

Run `KAT_RESONANCE_REQUIREMENTS` in the console to show the setup requirements. This is particularly useful when a resonance test succeeds but graph generation reports missing Python modules.

If `[resonance_tester]` is not configured, KAT prints a help message and points to:

```text
https://www.klipper3d.org/Measuring_Resonances.html
```

---

## KAT status and version information

KAT may expose a small status/about command such as:

```ini
KAT_ABOUT
```

A quick sanity check command is also available:

```ini
KAT_SELFTEST
```

`KAT_SELFTEST` reports whether `PARK_TOOLHEAD`, `SAFE_PAUSE_Z_HOP`, and `END_PRINT` are loaded, which resume filament check mode is active, and how many `filament_switch_sensor` sections are found/enabled.

A typical console message can look like:

```text
KAT 0.4.0-dev active
Klipper Automation Toolkit
Sponsored and maintained by Hjort Creations
Repository: https://github.com/HjortCreations/klipper_KAT
```

This makes it easier to confirm that KAT is loaded and helps with support and troubleshooting.

---

## Current project structure

The repository itself is installed as the `KAT/` config folder:

```text
KAT/
    README.md                  Project documentation
    include_example.cfg        Example printer.cfg additions
    moonraker_example.cfg      Example Moonraker update-manager section
    about.cfg                  KAT status/about command
    core_features.cfg          Main KAT core entrypoint
    klipper_features.cfg       Baseline Klipper modules used by KAT
    variables.cfg              Shared KAT variables and user settings
    z_offset.cfg               Opt-in persistent print Z compensation
    PERSISTENT_Z_OFFSET.md      Setup, commands and compatibility notes
    temperature_control.cfg    Temperature command overrides and helpers
    fan_control.cfg            Filter and exhaust helpers
    kat_helpers.cfg            Shared movement, homing, park, and safety helpers
    motor_tests.cfg            Capability-aware diagnostic motor tests
    prime.cfg                  Prime and wipe helpers
    start_print.cfg            START_PRINT and start-related helpers
    end_print.cfg              END_PRINT flow
    pause_resume.cfg           PAUSE, RESUME, CANCEL_PRINT and filament events
    advanced_features.cfg      Shell-command based advanced features
    resonance_tools.cfg        Resonance and input shaper graph commands
    scripts/                   Shell scripts used by advanced features
```

Documentation and example files are not included directly by Klipper.

---

## Configuration philosophy

KAT uses one shared variable macro:

```ini
[gcode_macro KAT]
```

User-adjustable values are defined there. On a normal Moonraker Update Manager install, the `KAT/` folder is managed and may be read-only. Put machine-specific overrides in your own `printer.cfg` after the KAT include lines instead of editing `KAT/variables.cfg`.

Examples:

```ini
[include KAT/core_features.cfg]
[include KAT/advanced_features.cfg]

[gcode_macro KAT]
variable_default_material: '"PLA"'
variable_start_preheat_temp: 150.0
variable_start_preheat_minutes: 0.0
variable_start_wipe_before_z_home: False
variable_start_skew_profile: ""
variable_start_clear_skew: 1
variable_pause_park_position: '"front_center"'
variable_end_print_park_position: '"front_center"'
variable_end_clear_skew: 1
```

Only include the variables you want to change. KAT's defaults continue to supply the rest.

The goal is that users should not need to edit the logic macros for normal configuration.

---

## Design principles

### Do not duplicate firmware functionality

If Klipper already has a proper firmware-level feature, KAT should not rebuild it in macros.

Examples:

- Axis twist compensation should use Klipper's `[axis_twist_compensation]` module.
- Bed mesh should use Klipper's `[bed_mesh]` module.
- QGL and Z Tilt should use Klipper's native mechanisms.

KAT should orchestrate these features, not replace them.

### Let the printer config own hardware behavior

KAT should not try to take over every hardware-specific detail.

For example:

- If a machine has `[homing_override]`, KAT should respect it.
- If a machine has a custom wipe routine, KAT should call it, not hardcode wiper coordinates.
- If a machine has Beacon, KAT can use Beacon-specific commands.
- If a machine does not have Beacon, KAT should fall back to standard Klipper behavior.

### Prefer helpers over duplicated math

Shared calculations should live in helpers:

- safe Z-hop
- named park positions
- end-print Z movement
- conditional homing
- park feedrate calculation

Print macros should orchestrate the flow, not recalculate everything themselves.

### Be informative, not annoying

KAT should provide useful console messages, especially when something is skipped because the printer does not have that capability.

Examples:

```text
No QGL or Z_TILT configured, skipping
No bed_mesh configured, skipping
FILTER_ON not found, skipping
```

### Avoid unwanted automatic filament movement

KAT should not automatically load, unload, purge, or perform aggressive filament handling unless the user explicitly configures that behavior.

Sensors should report events. KAT should pause, save state, inform the user, and resume safely.

---

## About Hjort Creations

KAT is developed, sponsored, and maintained by Hjort Creations.

Hjort Creations is a Swedish additive manufacturing company working with large-format FDM, machine development, Klipper/Kalico workflows, and industrial 3D printing applications.

Read more:

```text
https://hjortcreations.se
```

---

## Credits and inspiration

KAT is built on top of the Klipper/Kalico ecosystem and is inspired by the work, ideas, documentation, and tooling from several open-source projects and communities.

Special thanks and inspiration from:

- Klipper
- Kalico
- Klipper-Adaptive-Meshing-Purging
- RatOS
- KIAUH
- Mainsail
- Moonraker
- Fluidd
- Beacon
- Voron
- The wider Klipper macro and 3D printing community

KAT is not affiliated with or officially endorsed by these projects unless explicitly stated. They are listed here because their work and ideas have helped shape how KAT is designed.

Project repository:

```text
https://github.com/HjortCreations/klipper_KAT
```

---

## Status

KAT is in early development.

The architecture is being defined and core files are being built step by step.

Expect changes while the project is still moving toward a stable first release.
