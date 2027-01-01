# Changelog

## [0.14.0] - 2027-01-01

### Changed

- Track [Hearth 0.14.0](https://github.com/knowald/ha-hearth/releases/tag/0.14.0)
- Size the camera popup to the picture and the screen
- Show the star in popups only on screens that offer favorites

### Added

- Choose where favorites are offered: on phone-width screens, on every screen or nowhere
- Add a Reload button to the message about a lost connection

### Removed

- Remove the attributes and the entity id from the camera popup

### Fixed

- Reconnect to Home Assistant by itself when a wall panel loses its connection
- Keep the saved sign-in when Home Assistant refuses it only for a moment
- Keep the page open when Reload is pressed while Hearth cannot be reached
- Hide the stream token of a camera from its attributes

## [0.13.0] - 2026-12-07

### Changed

- Track [Hearth 0.13.0](https://github.com/knowald/ha-hearth/releases/tag/0.13.0)

### Added

- Set the sidebar width under Settings > Size and spacing, from 240 to 400 px, with an override per screen under This screen

### Fixed

- Keep the controls of the climate and temperature cards inside the card in a narrow column
- Fit the sidebar clock with seconds into a narrow sidebar

## [0.12.2] - 2026-12-06

### Changed

- Track [Hearth 0.12.2](https://github.com/knowald/ha-hearth/releases/tag/0.12.2)

### Fixed

- Load charts, sensor history, forecasts and the energy and calendar widgets for regular Home Assistant users
- Stop showing "Some Home Assistant data may be out of date" to regular Home Assistant users
- Close the token prompt once Home Assistant accepts a regular user's token

### Added

- Say under Settings > Alerts when a screen is connected as a regular user and automations cannot reach it

## [0.12.1] - 2026-12-06

### Changed

- Track [Hearth 0.12.1](https://github.com/knowald/ha-hearth/releases/tag/0.12.1)

### Fixed

- Show only the color controls a light supports in the light popup
- Start vacuum cleaning modes that are button helpers
- Show the whole camera picture in the camera popup

## [0.12.0] - 2026-11-26

### Changed

- Track [Hearth 0.12.0](https://github.com/knowald/ha-hearth/releases/tag/0.12.0)
- Load the popups and the search after the dashboard is on screen, and offer a reload when one could not be loaded

### Added

- Add a gauge card that shows one reading on a range as an arc or with a needle
- Color parts of a gauge's range with segments set in the card editor
- Add a chart card that draws the recorded history of up to six entities as lines or bars
- Show the last hour, day, week or month on a chart card

### Fixed

- Show the energy widget's usage in kWh when the meter records Wh or MWh

## [0.11.0] - 2026-11-12

### Changed

- Track [Hearth 0.11.0](https://github.com/knowald/ha-hearth/releases/tag/0.11.0)
- Move Open controls on the media card next to play and pause

### Added

- Show the queue of Music Assistant players in the full player when the `mass_queue` integration is installed
- Play a track from the Music Assistant queue with a tap

### Fixed

- Open the full player with a tap on the media card's art or track
- Offer Retry when the queue could not be loaded instead of loading forever
- Update the queue when shuffle is turned on or off

## [0.10.1] - 2026-11-01

### Changed

- Track [Hearth 0.10.1](https://github.com/knowald/ha-hearth/releases/tag/0.10.1)

### Fixed

- Switch lights without brightness on and off with a tap, and show them as On instead of a percentage

## [0.10.0] - 2026-10-31

### Changed

- Track [Hearth 0.10.0](https://github.com/knowald/ha-hearth/releases/tag/0.10.0)
- Move page tabs, search, edit and screen settings into a bar at the bottom of the phone screen
- Show the time, date and weather in one row at the top of the phone screen instead of the large clock and weather card
- Show the clock's AM or PM small on the same line as the time
- Put the thermostat target between its minus and plus buttons on the temperature card
- Show the page header readings as plain values instead of boxes
- Lay out the Settings sheet in label and control rows with a single close button
- Show whether a This screen setting follows the dashboard, with a link to reset it
- Group the card types when adding a card and preview the selected one
- Start new entity and climate cards with entities from the page

### Added

- Choose which readings a page header or header card shows

### Fixed

- Draw a single focus outline on the card search field

## [0.9.0] - 2026-10-31

### Changed

- Track [Hearth 0.9.0](https://github.com/knowald/ha-hearth/releases/tag/0.9.0)

### Added

- Fade the screen to black and back when the presence sensor changes
- Wait a set time after the presence sensor clears before the screen changes
- Show a dimmed sleep screen instead of black while nobody is around
- Show what the presence sensor reads under its setting
- Start the sleep screen after 15 or 30 seconds

### Fixed

- Keep the screen as it is when the presence sensor becomes unavailable
- Keep the screen dark when an automation puts it to sleep while nobody is around

## [0.8.0] - 2026-10-30

### Changed

- Track [Hearth 0.8.0](https://github.com/knowald/ha-hearth/releases/tag/0.8.0)
- **Breaking:** Require a Home Assistant token for every save, so scripts that save without one now get an error
- Put every setting in one Settings sheet, with a section list and a search field

### Added

- Let AI agents and scripts change the dashboard through an agent API or an MCP server
- Move the dashboard a few pixels once a minute to protect OLED screens from burn-in
- Preview the sleep screen in Settings and change its clock font, position and background
- Keep a screen black while a presence sensor reports nobody around
- Keep the dashboard in the add-on config folder, where the SSH and Samba add-ons and Home Assistant backups reach it. The first start copies it over from the old location

## [0.7.0] - 2026-10-05

### Changed

- Track [Hearth 0.7.0](https://github.com/knowald/ha-hearth/releases/tag/0.7.0)
- Group Hearth's settings by what they affect, with per-screen settings under This screen

### Added

- Show Hearth in every language Home Assistant supports
- Tap a card to edit it, duplicate cards, move them between pages and undo a removal
- Ask before unsaved changes are dropped
- Set tap and hold actions on tiles
- Let automations switch pages and wake or sleep the screen
- Show to-do lists and render templates in cards
- Show photos, a sky that follows the sun or the playing track on the sleep screen
- Change the theme on a schedule or by season

## [0.6.0] - 2026-10-03

### Changed

- Track [Hearth 0.6.0](https://github.com/knowald/ha-hearth/releases/tag/0.6.0), which includes [Hearth 0.5.1](https://github.com/knowald/ha-hearth/releases/tag/0.5.1)

### Added

- Scale the whole interface from 50 to 200 percent, with a separate scale for phones
- Set separate side and top/bottom padding for phones
- Show a small clock with the date at the start of the phone page strip
- Highlight an entity tile from another entity or a list of states

### Fixed

- Give the media popup's playback controls the full width on phones
- Show at most two columns per card on phones, and one tile per row while editing
- Stop a vertical drag or a second finger on a light or blind tile from toggling it
- Set a popup slider where you tap it
- Keep sheets, toasts and the edit button clear of the notch and the home indicator
- Stop iOS from zooming in when you tap a text field
- Make drag handles, progress bars and volume bars easier to touch

## [0.5.0] - 2026-09-28

### Changed

- Track [Hearth 0.5.0](https://github.com/knowald/ha-hearth/releases/tag/0.5.0), which adds a movable sidebar, swipe between pages, alerts and sleep screen images

## [0.4.0] - 2026-09-26

### Changed

- Track [Hearth 0.4.0](https://github.com/knowald/ha-hearth/releases/tag/0.4.0), which adds web page cards, background images and WebRTC camera support

### Added

- Add the beta and edge add-ons, which follow Hearth prereleases and the latest `master` build

## [0.3.0] - 2026-09-23

### Changed

- Track [Hearth 0.3.0](https://github.com/knowald/ha-hearth/releases/tag/0.3.0), which explains connection and configuration errors on screen

## [0.2.0] - 2026-09-22

### Changed

- Track [Hearth 0.2.0](https://github.com/knowald/ha-hearth/releases/tag/0.2.0), which adds YAML export and import, saved versions and a better phone layout

## [0.1.3] - 2026-09-21

### Fixed

- Track [Hearth 0.1.3](https://github.com/knowald/ha-hearth/releases/tag/0.1.3), which fixes the Invalid redirect URI error in Ingress

## [0.1.2] - 2026-09-21

### Fixed

- Track [Hearth 0.1.2](https://github.com/knowald/ha-hearth/releases/tag/0.1.2), which fixes login through Nabu Casa Ingress

## [0.1.1] - 2026-09-21

### Changed

- Publish images on releases only, so development pushes no longer overwrite released versions

### Added

- Add the optional `hass_public_url` setting for direct-port access

### Fixed

- Track [Hearth 0.1.1](https://github.com/knowald/ha-hearth/releases/tag/0.1.1), which fixes login through HTTPS Ingress and Nabu Casa

## [0.1.0] - 2026-09-20

_Initial release, tracking [Hearth 0.1.0](https://github.com/knowald/ha-hearth/releases/tag/0.1.0)._

[0.14.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.14.0
[0.13.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.13.0
[0.12.2]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.12.2
[0.12.1]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.12.1
[0.12.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.12.0
[0.11.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.11.0
[0.10.1]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.10.1
[0.10.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.10.0
[0.9.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.9.0
[0.8.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.8.0
[0.7.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.7.0
[0.6.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.6.0
[0.5.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.5.0
[0.4.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.4.0
[0.3.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.3.0
[0.2.0]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.2.0
[0.1.3]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.1.3
[0.1.2]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.1.2
[0.1.1]: https://github.com/knowald/addon-ha-hearth/releases/tag/0.1.1
[0.1.0]: https://github.com/knowald/addon-ha-hearth/tree/e467ebb
