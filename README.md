# OpenCreator Send

An OrcaSlicer plugin for the Creator 5 and Creator 5 Pro on OpenCreator CFW. It opens a setup window when you send a sliced plate to the printer, then lets Orca's normal upload carry on.

It needs OrcaSlicer 2.5 or newer, with plugins.

## What the window does

| Section | What it changes | How long it lasts |
| --- | --- | --- |
| **Filament to lane** | Which AFC lane feeds each tool the print uses, with `SET_MAP`. Shows each lane's filament, warns on another material and blocks on an empty lane. **Auto match** picks by material, then colour. Your last-used mapping is remembered per printer | Stays on the printer, like the printer screen's mapping |
| **Temperatures** | Bed, chamber (on the Pro) and a separate nozzle temperature for every tool the print uses, written as `BED`, `CHAMBER` and `HOTEND0…3`. Values are validated before anything changes, and your last-used values are remembered per printer | This print |
| **This print only** | Flow calibration, purge, purge line, purge line for every tool, bed leveling, host pressure advance (when the printer has it) and the build plate check, as [`C5_PRINT_START` parameters](https://opencreator.readthedocs.io/en/latest/toggle-features/#for-one-print-only). The boxes start at the printer's switches. On a multi-tool print, **Notower** purges into the bucket after each tool change instead of a prime tower: it writes `; poop=<grams>` at the top of the file (0.05 g by default) and `POOP`/`DENSITY` on the `C5_PRINT_START` line, remembered per printer. It needs a poop bucket fitted on the printer; a nozzle brush is recommended | This print. The switches aren't touched |
| **Timelapse** | Adds `TIMELAPSE_TAKE_FRAME` at each layer change in this file, or removes it | This print. If the printer's timelapse is off or not in layer mode, ticking it turns that on, and that stays |

**Apply & send** changes the printer first and the file last, so a failure leaves the file as OrcaSlicer made it. It's refused while the printer is printing, paused or running a macro, or when AFC has an error. **Send unchanged** skips setup, and works during a print. Queueing is Moonraker's own: with `queue_gcode_uploads: True` under `[file_manager]`, an **Upload and Print** that can't start joins its job queue, and the window tells you when that will happen. With `automatic_transition` off under `[job_queue]`, start the next job from Fluidd or Mainsail. **Cancel send** stops the send.

File exports and other printers' profiles don't open the window. If the window can't open, the send carries on unchanged.

## Install

1. Copy `opencreator_send_any.py` to `orca_plugins/opencreator_send/` in OrcaSlicer's data folder (Help > Show Configuration Folder), then restart Orcasclier and enable it under File > Plugins. The `_any` ending is the target OS suffix Orca Cloud asks for: the plugin is plain Python and runs on every OS.
2. In Orcasclier, open the Printer connection section. Change host to Moonraker and enter the Moonraker address. OrcaSlicer asks for network and thread permission on first use.
3. In the printer's Basic Information, under Advanced, disable/uncheck **Use 3MF instead of G-code** so it is disabled. The window only opens on Orca's plain G-code upload; with Use 3MF on, the plugin says so and the print is sent unchanged.
4. Next in OrcaSlicer, in the process section, choose Others. Scroll down to "Slicing Pipeline Plugin. Click Add plugin. Choose **OpenCreator Send** (`slicing_pipeline_plugin`).
5. Finally, in the file menu, in Preferences, under the Developer tab, enable/check **Use printer agents instead of print hosts** so it is enabled. 

To see what it did on a send, read `opencreator_send.log` next to the plugin.

## How options reach the printer

When an option differs from its switch, the plugin puts a `C5_PRINT_START` line at the top of the file, because an explicit line replaces the one the firmware generates. `start_command` builds it the same way, then adds the options. If `creator5_start_command` in Kalico's `virtual_sdcard.py` changes, change this too; the test below compares them. With no options changed, the file keeps using the firmware's own command.

## Tests

```sh
python3 tests/test_send.py path/to/kalico/klippy/extras/virtual_sdcard.py
python3 tests/test_entry.py
```
