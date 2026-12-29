# Home Assistant Blueprints

A collection of Home Assistant automation blueprints by Fabian Kemper.

## Appliance cycle (washing machine, dryer, ...)

`blueprints/automations/fabiankemper/appliance_cycle_v1.yaml` tracks an
appliance by its power usage and sends a notification when it is finished.

| Change | Triggered by |
| --- | --- |
| `Bereit` / `Fertig` → `Läuft` | Power above the start threshold (default: 10 W for 2 min) |
| `Läuft` → `Fertig` | Power below the stop threshold (default: 5 W for 5 min), sends the notification |
| `Fertig` → `Bereit` | **Manually only:** dashboard card, button, door sensor, ... |

### Setup

Repeat steps 2 to 5 for each appliance.

1. Copy the blueprint to
   `<config>/blueprints/automation/fabiankemper/` and reload the automations
   (**Developer Tools → YAML → Automations**).
2. Create a **Dropdown** helper (**Settings → Devices & Services → Helpers**),
   e.g. `Waschmaschine Status`, with the options `Bereit`, `Läuft` and `Fertig`.
3. Create an automation from the blueprint. Select the power sensor (in W, not
   kWh), the helper and the devices to notify.
4. Optional: add one or more **Reset Triggers**, e.g. a button press or the
   door contact of the machine changing to open.
5. Optional: add the two dashboard cards from `samples/` (needs
   [Mushroom](https://github.com/piitaya/lovelace-mushroom)). Paste each file into
   its own **Manual** card and replace the entity IDs with your own:
   - `mushroom_*_status.yaml` shows the status and the current power. A tap opens
     the helper's details.
   - `mushroom_*_reset.yaml` is the reset button, e.g. **Waschmaschine ausgeräumt**.
     It sets the helper back to `Bereit`. It is green while the status is `Fertig`,
     grey while `Bereit` and hidden while `Läuft`, so that a tap can't interrupt
     the tracking of a running cycle:

   ```yaml
   tap_action:
     action: perform-action
     perform_action: input_select.select_option
     target:
       entity_id: input_select.waschmaschine_status # your helper
     data:
       option: Bereit
   ```

### Notes

- A reset through the automation only works while the status is `Fertig`. In any
  other state it is ignored, including a door opened during the stop delay, just
  before `Fertig`.
- Running the automation by hand (**Run actions**) does the same as the
  reset button.
- If you forget the reset, the next cycle is still detected.
- Don't use `started` or `finished` as the trigger ID of a reset trigger. The
  blueprint uses them itself.
- **Updating from the version with the automatic reset:** "Reset to idle after"
  no longer exists. Without a reset trigger or the reset button, the
  status stays `Fertig` until the next cycle or until you change the helper.

## Themes

`themes/lieblingsmubs.yaml` recolours the energy dashboard
(`/energy/electricity`, gas, water) and the general chart palette
(`graph-color-1` … `graph-color-36`), based on the
[lieblingsmubs](https://colors.fabiankemper.de/) colour scheme. Everything
else keeps the default Home Assistant look.

### Install

1. Copy `themes/lieblingsmubs.yaml` to `<config>/themes/`.
2. Enable themes in `configuration.yaml`, if not done already:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

3. Restart Home Assistant (first time only). After that, editing the theme
   only needs **Developer Tools → YAML → Themes** (`frontend.reload_themes`).
4. Select it under **Profile → Theme** (per user and per browser), or make it
   the default for everyone:

   ```yaml
   action: frontend.set_theme
   data:
     name: lieblingsmubs
   ```

### Notes

- The `graph-color-*` palette is shared by every chart in Home Assistant,
  not only the energy panel.
- Variable names can change between frontend releases. If a colour doesn't
  apply, inspect the chart in your browser's DevTools and search the computed
  styles for `--energy-` / `--graph-color-` to get the current names.
- With several sources of one type (e.g. many grid meters), HA colours them
  from `energy-<type>-color-<index>`. If that isn't set, it darkens the base
  colour per row, which fades to grey. The theme defines
  `energy-grid-consumption-color-0` … `-35`. Other types (`solar`,
  `battery-out`, …) take the same suffix if you need them.
- Series beyond 36 use Home Assistant's built-in colours for those slots.
  To keep them on-palette, add more `graph-color-N` entries.
