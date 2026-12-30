# Home Assistant blueprints

My collection of Home Assistant blueprints.

## Automations

### Contact Sensor Left Open Notification

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/jchonig/ha_blueprints/blob/main/automations/contact-sensor-left-open-notification.yaml)

Send a phone notification when a door, window, or other
`binary_sensor` or `input_boolean` stays in its issue state for a set
time, optionally repeating it until resolved, and clear it when the
sensor returns to normal. Supports several notify services, an extra
condition, and custom actions on open and close. Cloned from
[Raukze's blueprint](https://gist.github.com/Raukze/27fe0c6bf6d91b8ae2ab5e11880509ba);
see the
[community post](https://community.home-assistant.io/t/contact-sensor-door-or-window-left-open-notification/652571)
for details.

### Daylight Saving Sync

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/jchonig/ha_blueprints/blob/main/automations/dst_sync.yaml)

Ensures devices that support daylight saving time (i.e. thermostats
that display the time) are are updated with the current state of
daylight saving.

### Leak Notification

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/jchonig/ha_blueprints/blob/main/automations/leak_notification.yaml)

Send a notification when a moisture sensor turns on.
Based on [this gist](https://gist.githubusercontent.com/bbbenji/d4d1fe1856ec54370a422508c8963f2a/raw/f64638a09727cd62141001d99d09ed4444e5a1af/leak-detector-notifier.yaml)

### Voice Timer

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/jchonig/ha_blueprints/blob/main/automations/voice_timer_alert.yaml)

Start a `timer` helper by voice, get a spoken confirmation of the
duration, and get an alert (looping sound, TTS, and/or a phone
notification) on the same Assist satellite when it finishes. Say a
stop phrase naming the timer, tap the notification button, or press
the satellite's physical button to silence it — only the timer helper
itself needs to be created by hand.

A timer started some other way (a dashboard tile, a Tessera screen
with the [Timers plugin](https://github.com/heronimonimo/tessera-timers),
the HA UI) alerts on a default Assist satellite. Add the screen's
"Timers done" sensor (plugin 0.4.0+) and the timer's Stop button on
the screen silences its alert too, even with several timer tiles; its
+1m button snoozes it. Add the screen's "Silence timers" button and
silencing the alert any other way silences the screen as well.

## Scripts

### ZSE50 Siren Alert

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/jchonig/ha_blueprints/blob/main/automations/zse50_siren_alert.yaml)

Creates a callable script that plays a specific tone on one or more ZSE50
siren devices. Create one script instance per alert sound you need and call
it from other automations — no helper entities required.

## Dependency updates

[Renovate](https://docs.renovatebot.com) (`renovate.json`) opens pull
requests for the GitHub Actions in the version-bump workflow, pinned by
digest.
