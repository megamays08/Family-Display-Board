# Family Board

A 7-inch touchscreen for the wall that shows today's calendar, where the parents are, and each kid's chores, points and streaks. It runs on ESPHome and Home Assistant.

![Home screen](images/home-screen.png)

All names, entity IDs and data here are examples.

## What it does

- **Calendar:** today's events on the Home screen, with a Today page for the next few days. Events with "private" in the title never show.
- **Locations:** place, distance and drive time home for two adults.
- **Chores:** each kid has her own page with an optional PIN. Routines award points right away; bigger chores wait for a parent to approve from a phone notification.
- **Points and prizes:** kids save points for prizes you set.
- **Streaks:** finishing half of the day's routines keeps a streak alive, and finishing all of them earns a bonus. Both amounts are adjustable.
- **School break switch:** school-day routines stop counting toward streaks while it is on.
- **Themes:** Christmas, New Year's, Valentine's Day, Easter, or the weather outside.
- **House alerts:** banners for a water leak or crawlspace condensation.

## Hardware

Waveshare ESP32-S3-Touch-LCD-7B (7-inch, 1024x600, Type B)

## Files

| File | Where it goes |
|---|---|
| `ha_family_board.yaml` | Home Assistant, in `/config/package/` (some editors show this as `/homeassistant/package/`) |
| `family-board.yaml` | ESPHome Device Builder, as a new device |
| `dashboard_chores.yaml` | Home Assistant, as a new dashboard (optional) |
| `secrets.yaml.example` | Copy the lines into your ESPHome `secrets.yaml` |

## Install

1. Add this to `configuration.yaml`. If you already have a `homeassistant:` block, add only the `packages` line to it.
   ```yaml
   homeassistant:
     packages: !include_dir_named package
   ```
2. Change the names and entity IDs (see below).
3. Put `ha_family_board.yaml` in the `package` folder and restart Home Assistant.
4. Fill in your ESPHome secrets, then flash `family-board.yaml` through the USB-C port marked **UART**. Later updates can be wireless. Needs ESPHome 2026.7.0 or newer.
5. In **Settings > Devices & services > ESPHome > Family Board > Configure**, turn on **Allow the device to perform Home Assistant actions**. Chore taps do nothing without it.

## Change these to yours

**Names:** find and replace `Jack`, `Emma`, `Jenny` and `Lucy` in all three `.yaml` files, including the lowercase versions. The kids are also `j` and `l` inside the code; leave those alone. The letters in the round avatars are set separately in `family-board.yaml`.

**Entities:** these are in `ha_family_board.yaml`.

| Example entity | What it is |
|---|---|
| `person.jack`, `person.emma` | Home Assistant people |
| `sensor.jack_phone_*`, `binary_sensor.jack_phone_is_charging`, `device_tracker.jack_phone` | Companion app, Android |
| `sensor.emma_iphone_*`, `binary_sensor.emma_iphone_focus`, `device_tracker.emma_iphone` | Companion app, iPhone |
| `notify.mobile_app_jack_phone`, `notify.mobile_app_emma_iphone` | Phones that get approvals and leak alerts |
| `sensor.home_jack_distance`, `sensor.home_jack_direction_of_travel` (and Emma's) | Proximity integration |
| `sensor.waze_jack_to_home`, `sensor.waze_emma_to_home` | Waze Travel Time integration |
| `calendar.family`, `calendar.birthdays`, `calendar.holidays_in_united_states` | Calendars |
| `weather.forecast_home` | Weather forecast |
| `sensor.weather_station_*` | Optional backyard weather station; the forecast is used without it |
| `sensor.weather_alerts` | Optional National Weather Service alerts, with an `alerts` attribute |
| `binary_sensor.leak_sensor_kitchen_sink_moisture` | Leak sensor |
| `sensor.cellar_sensor_*`, `sensor.crawlspace_sensor_*`, `binary_sensor.crawlspace_vent_condensation_risk` | Cellar and crawlspace sensors |
| `climate.downstairs_thermostat`, `climate.upstairs_thermostat` | Thermostats |

## Editing chores and prizes

The starting list loads once, on the first restart. After that, nothing here needs a reflash.

**With the dashboard (recommended):** `dashboard_chores.yaml` has a Chores page for approvals and prizes, and an Edit chores page for chores, prizes, PINs and streak rules.

1. Go to **Settings > Dashboards > Add dashboard** and create a new one with the URL `home-dashboard`. The approval notifications open this address.
2. Open it and choose **Edit > three-dot menu > Raw configuration editor**.
3. Replace everything with the contents of `dashboard_chores.yaml` and save.

If you renamed the kids, rename them in this file too.

**Without it:** edit the same settings in **Settings > Devices & services > Helpers**, and change `/home-dashboard/chores` in `ha_family_board.yaml` to a page of your own.

## Privacy

- The screen shows where people are to anyone standing in front of it.
- The PINs keep siblings out of each other's pages. They are stored as plain text in Home Assistant and are not real security.
- Before sharing your own version, remove names, phone entity IDs, calendar IDs (they often contain an email address) and `secrets.yaml`.

## License

[MIT](LICENSE)
