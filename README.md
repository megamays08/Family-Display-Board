# Family Board

A 7-inch touchscreen for the wall that shows today's calendar, where the parents are, and each kid's chores, points and streaks. It runs on ESPHome and Home Assistant.

![Home screen](images/home-screen.png)

All names, entity IDs and data here are examples.

**Jump to:** [Dependencies](#dependencies) · [Install](#install) · [Family locator](#family-locator) · [Themes](#themes) · [How chores work](#how-chores-work) · [Troubleshooting](#troubleshooting) · [Known limits](#known-limits)

## What it does

- **Calendar:** today's events on the Home screen, with a Today page for the next few days. Events with "private" in the title never show.
- **Locations:** place, distance and drive time home for two adults. Needs the [Companion app](#family-locator) on both phones.
- **Chores:** each kid has her own page with an optional PIN. Routines award points right away; bigger chores wait for a parent to approve from a phone notification.
- **Points and prizes:** kids save points for prizes you set.
- **Streaks:** finishing half of the day's routines keeps a streak alive, and finishing all of them earns a bonus. Both amounts are adjustable.
- **School break switch:** school-day routines stop counting toward streaks while it is on.
- **[Themes](#themes):** Christmas, New Year's, Valentine's Day, Easter, Halloween, Thanksgiving, or the weather outside.
- **House alerts:** banners for a water leak or crawlspace condensation.

## Hardware

Waveshare ESP32-S3-Touch-LCD-7B (7-inch, 1024x600, Type B)

## Dependencies

Nothing here is installed by the package. Set up what you need first, then match the entity IDs in [Change these to yours](#change-these-to-yours).

**Required**

| You need | Used for |
|---|---|
| [ESPHome](https://esphome.io/) 2026.7.0 or newer | The screen's firmware |
| Home Assistant packages turned on in `configuration.yaml` | Loading `ha_family_board.yaml` (see [Install](#install)) |

**Needed for each feature**

| Feature | You need | Without it |
|---|---|---|
| Adult location cards | [Companion app](https://companion.home-assistant.io/) on each adult's phone, assigned to a person | Cards show `--` or `unknown` |
| Distance and direction | [Proximity](https://www.home-assistant.io/integrations/proximity/) | Shows `--` |
| Drive time home | [Waze Travel Time](https://www.home-assistant.io/integrations/waze_travel_time/) | ETA shows `--` |
| Chore approvals and leak alerts on phones | Companion app with notifications allowed | Approve from the dashboard instead; no phone alerts |
| Calendar and Today page | A calendar integration, such as [Google Calendar](https://www.home-assistant.io/integrations/google/) | Home shows "Waiting for Home Assistant" |
| Weather themes and forecast | A weather integration, such as [Met.no](https://www.home-assistant.io/integrations/met/) | Standard theme; no forecast |

**Optional**

| Extra | You need | Without it |
|---|---|---|
| Live backyard weather | A weather station with temperature, wind and rain sensors | The forecast is used |
| Weather warnings | [Weather Alerts](https://github.com/custom-components/weatheralerts) (community integration, US only) | No warnings shown |
| Water leak banner | Any leak sensor | No banner; left off the Today page |
| Crawlspace banner | A binary sensor of your own that turns on when condensation is likely | No banner |
| Cellar and crawlspace readings | Temperature and humidity sensors | Left off the Today page |
| Thermostat readings | Two `climate` entities | Left off the Today page |

**Not needed:** chores, points, prizes, streaks and PINs work with only the package and the screen. The dashboard uses no custom cards.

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

## Family locator

The two adult cards depend on the [Home Assistant Companion app](https://companion.home-assistant.io/) on each adult's phone. The app sends location and phone status to Home Assistant, and the package turns that into the short lines of text the screen shows. The example uses one Android phone (Jack) and one iPhone (Emma).

### What the screen shows

| On the screen | Where | Comes from |
|---|---|---|
| Place: "Home", a zone name, or a street address | Home | `person` entity, then the geocoded location sensor when away from every zone |
| Since: when they arrived or left | Home, details | `person` entity |
| Distance and direction | Home; distance also on details | Proximity integration |
| ETA home | Home, details | Waze Travel Time integration |
| Full street address | Details | Geocoded location sensor |
| Battery level and charging | Details | Battery sensors |
| Time since the last location update | Details | `device_tracker` entity |
| Ringer or call status (Android), Focus status (iPhone) | Details | Phone status sensors |

"Details" is the page that opens when you tap an adult's card.

### Phone sensors to turn on

In the Companion app, open its settings and find the sensor list. Some sensors are off until you enable them.

| Data | Android (Jack) | iPhone (Emma) |
|---|---|---|
| Location | `device_tracker.jack_phone` | `device_tracker.emma_iphone` |
| Street address | `sensor.jack_phone_geocoded_location` | `sensor.emma_iphone_geocoded_location` |
| Battery | `sensor.jack_phone_battery_level` | `sensor.emma_iphone_battery_level` |
| Charging | `binary_sensor.jack_phone_is_charging` | `sensor.emma_iphone_battery_state` |
| Phone status | `sensor.jack_phone_phone_state`, `sensor.jack_phone_ringer_mode` | `binary_sensor.emma_iphone_focus`, `sensor.emma_iphone_focus_name` (optional) |

Allow location access **all the time** (Android) or **Always** (iPhone), or the cards go stale when the app is closed. Phone status needs extra permission: Phone on Android, Focus on iPhone.

**Two phones of the same type?** In `ha_family_board.yaml`, copy the matching person's `battery` and `reach` sensors and change the names.

### Set up the rest in Home Assistant

1. **People:** under **Settings > People**, assign each phone's `device_tracker` to its person.
2. **Zones:** add places like work and school. The screen shows the zone's name instead of a street address.
3. **Proximity:** add the integration for your Home zone and track both people. This creates `sensor.home_jack_distance` and `sensor.home_jack_direction_of_travel`.
4. **Waze Travel Time:** add one entry per adult, from `person.jack` to `zone.home`, named so the entity is `sensor.waze_jack_to_home`. The package refreshes it every 3 minutes while that person is away.

### What is shared, and with whom

- **Home Assistant** receives exact coordinates, the street address, battery level and phone status. It also keeps a history of them.
- **The screen** receives only the finished text: place, address, distance, ETA, battery and status. It never receives coordinates.
- **Waze** receives each person's location and your home location to work out the drive time. Leave this integration out if you don't want that; the ETA then shows `--`.
- **Google or Apple** may be involved in turning coordinates into a street address, because the phone's own address lookup does that step.
- **Call details are never read.** The Android sensor says only whether the phone is idle, ringing or on a call.

### Share less

- **Ask first.** Everyone tracked should know what is shown and agree to it.
- **Hide addresses:** make these two changes in `ha_family_board.yaml`, for each adult. No reflash needed.
  - In `FL Jack address`, replace the whole `state:` with `state: "Address hidden"`.
  - In `FL Jack place`, replace the `{% elif s == 'not_home' %}` line with `{% elif s == 'not_home' %}Away`. Zone names still show.
- **Hide phone status:** turn off the phone state, ringer and Focus sensors in the app.
- **Keep it out of history:** add this to `configuration.yaml`, or add the lines to your existing `recorder:` block.
  ```yaml
  recorder:
    exclude:
      entity_globs:
        - sensor.fl_*
        - sensor.*_geocoded_location
      entities:
        - device_tracker.jack_phone
        - device_tracker.emma_iphone
  ```

## Themes

The screen changes its colors, decorations and headline for holidays, and matches the weather outside the rest of the year.

![Eight of the themes](images/themes.png)

Sample data. Left to right, top to bottom: Christmas, New Year's, Valentine's Day, Easter, Halloween, Thanksgiving, rain, and a clear night.

### Choosing a theme

Change **Wall screen theme** on the Edit chores page or under Helpers. It takes effect right away, with no reflash.

| Setting | What it does |
|---|---|
| **Auto** (default) | Follows the calendar below, and the weather in between |
| Weather | Always matches the weather, even on holidays |
| Christmas, Christmas without snow, New Year's, Valentine's Day, Easter, Halloween, Thanksgiving | Stays on that theme |
| Standard | Plain dark theme with no decorations |

### Holidays in Auto

| Theme | Dates | What you see |
|---|---|---|
| Christmas | December 1-25 | String lights, Santa hats, falling snow and a countdown |
| New Year's | December 26 - January 1 | String lights, confetti and a countdown |
| Valentine's Day | February 7-14 | String lights, floating hearts and a countdown |
| Easter | The week before, through Easter Sunday | String lights, falling eggs and a countdown |
| Halloween | October 25-31 | String lights, blowing leaves and a countdown |
| Thanksgiving | The week through Thanksgiving Day (US) | String lights, blowing leaves and a countdown |

On New Year's Eve the screen stays bright past its usual 10 PM dimming. It counts down the last 10 seconds before midnight in giant numbers, then shows the new year.

### Weather

- **Looks:** sunny, partly cloudy, cloudy, rain, heavy rain, storm, snow, freezing and windy, with separate night versions for clear, partly cloudy, cloudy and freezing.
- **Headline:** the temperature and conditions, such as "58° and raining".
- **Source:** your weather station if you have one, otherwise the forecast. New weather has to last 10 minutes before the screen changes, so it doesn't flicker between looks.
- **Weather warnings:** an active warning replaces the headline in amber, in any theme.

### Change the colors or add a holiday

Every look is one line in `ha_family_board.yaml`, under "Wall screen looks". Edit it, then go to **Developer Tools > YAML** (called **Tools** in newer versions) and reload **Template entities**. The parts are separated by `|`, in this order:

1. Page color
2. Adult card and calendar color
3. Kid card color
4. Chore button color
5. Soft text color
6. Back link color
7. Four string light colors, or `-` for none
8. Santa hats: `1` or `0`
9. Falling shape: `none`, `snow`, `confetti`, `rain`, `leaves`, `hearts`, `eggs`, `stars` or `clouds`
10. How many shapes, 24 at most
11. Three shape colors, with `|` between them
12. Weather icon letters; leave empty for holidays
13. Flags; leave empty

For example, to add a birthday theme for March 14:

1. In the `looks` list, add:
   ```yaml
   'birthday': '2B0A22|5A1746|8A2460|6E1C50|FFC4E0|FF9ED0|FF7AB6,FFD166,FFFFFF,7FD8FF|0|confetti|20|FF7AB6|FFD166|7FD8FF||',
   ```
2. In `Family Board season`, add this line just above `{% elif m == 12 and d <= 25 %}snow`. If the date falls inside another holiday, put it above that holiday instead, because the first match wins.
   ```yaml
   {% elif m == 3 and d == 14 %}birthday
   ```
3. In the `headline` part of `Family Board theme`, add this line just above `{% elif s == 'halloween' %}`:
   ```yaml
   {% elif s == 'birthday' %}Happy birthday!
   ```
4. Reload template entities.

Keep real birthdays and names out of any copy you share publicly.

## How chores work

### Types of chores

| Setting | What it means |
|---|---|
| **Routine** | Points are added as soon as she taps it. Tapping it again undoes it. |
| **Needs approval** | Turns amber and sends both parents a notification. Points are added when a parent approves. |
| **Together** | Both kids can do it. |
| **Solo** | Whoever claims it first gets it, and it locks for the other kid. |
| **Cooldown** | Hours before it can be done again, such as 4 hours for feeding pets. The clock starts when she claims it, not when it's approved. |
| **Max per day** | How many times it can be done in a day, or in a week for weekly chores. On Solo chores, both kids share the limit. |

On Solo chores, the dashboard also has **A parent did it**, which uses up a turn without giving points, and **Reopen now**, which ends the wait early.

### Streaks and bonuses

Every night at 11:55 PM, Home Assistant checks each kid's routines for the day.

- **Keeping a streak:** she needs at least half of that day's routines, rounded up. Change the percentage with **Streak goal**.
- **Perfect day:** finishing all of them adds 2 points. Change it with **Perfect day bonus**.
- **Streak bonuses:** +5 points at 3 days, +15 at 7 days and +50 at 30 days. Each is paid once per streak.
- **What counts:** routines that repeat every day, plus school-day and school-night ones on their days. Weekly, as-needed, Solo and approval chores don't count.
- **School break:** while the switch is on, school-day and school-night routines don't count.

The check also clears the day's check marks. Weekly chores clear on Sunday night. Anything tapped after 11:55 PM counts toward the next day.

### Prizes

Set prizes and their costs on the Edit chores page. A prize a kid can afford appears on the Chores page; tap it to spend her points.

## Editing chores and prizes

The starting list loads once, on the first restart. After that, nothing here needs a reflash.

**With the dashboard (recommended):** `dashboard_chores.yaml` has a Chores page for approvals and prizes, and an Edit chores page for chores, prizes, PINs and streak rules.

1. Go to **Settings > Dashboards > Add dashboard** and create a new one with the URL `home-dashboard`. The approval notifications open this address.
2. Open it and choose **Edit > three-dot menu > Raw configuration editor**.
3. Replace everything with the contents of `dashboard_chores.yaml` and save.

If you renamed the kids, rename them in this file too.

**Without it:** edit the same settings in **Settings > Devices & services > Helpers**, and change `/home-dashboard/chores` in `ha_family_board.yaml` to a page of your own.

## Troubleshooting

| Problem | Try this |
|---|---|
| Tapping a chore does nothing | Turn on **Allow the device to perform Home Assistant actions** under **Settings > Devices & services > ESPHome > Family Board > Configure**. |
| Everything is blank or unavailable | Check that the folder name matches `configuration.yaml`. This guide uses `package`; many setups use `packages`. Then restart Home Assistant. |
| The calendar says "Waiting for Home Assistant" | Check the three calendar IDs in `ha_family_board.yaml`, and remove any you don't have. |
| An update disappears and the old version comes back | Keep the board plugged in for at least a minute after updating, or it goes back to the previous version. |
| The picture shimmers or drifts | In `family-board.yaml`, lower `pclk_frequency` from 30MHz to 26.67MHz, then to 20MHz if needed. |
| The board keeps restarting | Leave the `psram` speed at 80MHz. Some of these boards can't run at 120MHz. |
| Locations are old | Check the location and background permissions for the Companion app on that phone. |
| The weather theme doesn't match outside | New weather has to last 10 minutes first. Also check that the theme is on **Auto** or **Weather**. |

## Known limits

- **Not yet tested from scratch.** It is new, and so far it runs only in the home it was built for. Nobody has reported a fresh install of this public version. If you try it, please open an issue and say how it went.
- It is built for exactly two adults and two kids. Changing that means editing both files.
- It uses miles, Fahrenheit and US holidays, and is in English only.
- It holds up to 24 chores and 12 prizes.
- The screen dims from 10 PM to 6:30 AM. Change the times near the top of `family-board.yaml`.

Built with Home Assistant 2026.12.3 and ESPHome 2026.12.2.

## Privacy

- The screen shows where people are to anyone standing in front of it. See [What is shared, and with whom](#what-is-shared-and-with-whom).
- The PINs keep siblings out of each other's pages. They are stored as plain text in Home Assistant and are not real security.
- Before sharing your own version, remove names, phone entity IDs, calendar IDs (they often contain an email address) and `secrets.yaml`.

## License

[MIT](LICENSE)
