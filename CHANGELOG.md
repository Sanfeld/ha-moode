# Changelog

## 1.6.2 (unreleased)

- Dashboard: every room is now its own framed panel, with its name, icon and status
  (Playing / Idle / Off) at the top and its cards inside, so the rooms are clearly apart
- Amplifiers get a real power button (lit when on) next to their volume slider; tapping
  the volume tile no longer switches the amplifier off by accident
- Fix: a room's Station selector showed the last station picked there, not the one
  the room is actually playing (for example after switching a room to Solo, which
  resumes whatever it played last). It now shows the playing station, or nothing

## 1.6.1 (unreleased)

Doorbell pause blueprint:

- New "Announcement volume": plays the announcement at a set volume on the players or
  amplifiers you choose, and puts their volume back afterwards (0 leaves it as it is)

## 1.6.0 (2026-11-27)

- **Master volume** ("one volume to rule them all"): a zone whose sender has Fixed volume
  now has a volume slider that sets every room playing in the zone. Each room spreads the
  master's 1-100 % over its own range (box options → Volume control → quietest/loudest),
  which also suits DACs that are silent at the bottom of their scale. Rooms without volume
  of their own can follow with their amplifier instead (only while it's on), or not at
  all. A room that joins the zone takes the master volume. Mute mutes all of them
- Dashboard: every room starts with its name as a heading (and a little icon
  guessed from the name); the zone has a gold "Master volume · all rooms" slider
- The actions `moode.sync_stations` and `moode.provision_multiroom` change the boxes'
  configuration, so (like the Stations panel) only Home Assistant administrators can call
  them. Automations and scripts keep working. Suggested in the Marketplace review
- README: moOde Audio is in the Marketplace's default catalog now

## 1.5.0 (2026-11-26)

- Multiroom setup from Home Assistant: when a new box is added, choose Stand-alone, Receiver
  (a room in an existing zone) or Sender, and Home Assistant sets it up in moOde's
  Configure → Multiroom: a receiver gets the zone's multicast address and the buffer/output
  settings of a room that already works, is switched on and added to the zone; a sender gets
  Loopback and the multiroom sender switched on. Audio device, DSP and volume type are
  not touched
- New action `moode.provision_multiroom` does the same for a box that's already added (for
  example after reinstalling moOde), with a "only show what would change" option
- Each box's device page shows which Raspberry Pi it is (e.g. "Pi-4B 1.4 4GB"), read once
  from moOde's System info
- Dashboard: a volume slider under each box, room and zone whose volume can be changed (Hardware
  or Software volume in moOde)

## 1.4.4 (2026-11-26)

Security fixes from the Home Assistant Marketplace review:

- Station pictures of the favourite buttons are no longer open to anyone who can reach
  Home Assistant: they need a login, or the button's own random access token, which is
  part of the picture URL (as Home Assistant's own image entities do)
- The Stations tab's commands (add, edit, delete, check, sync, restore, favourites...)
  are for Home Assistant administrators only. Other users see a short note there
- Discovery only reacts to moOde's own web service ("moOde audio player: ..."), not to
  every web server and MPD on the network

## 1.4.3 (2026-11-22)

- Stations tab: changing a favourite no longer jumps to the next box. The box reloads in
  Home Assistant when its favourites change, and the tab now waits for it to come back

## 1.4.2 (2026-11-21)

- A stopped box no longer shows an old song: moOde keeps the last song its own player
  played, even after the box has since been playing from a multiroom zone, so stopped
  players now show no song info at all (no title, artist, album, station or cover)

## 1.4.1 (2026-11-21)

Doorbell pause blueprint:

- New "Turn the volume down" mode, as an alternative to pausing: lowers chosen players or amplifiers
  to a set level and puts the volume back afterwards
- The announcement now plays before the volume goes down, so it isn't drowned out
- Adjustable time to pause or keep the volume down (5 s to 30 min) and announcement length
- Works with phone/tablet "Last notification" sensors, for doorbells whose rings don't reach
  Home Assistant (e.g. Yale video doorbells); a regular expression picks out ring notifications
- Fix: the very first ring of a doorbell that had never rung before was ignored

## 1.4.0 (2026-11-20)

- Station sync: a box can keep the other boxes' radio stations as an exact copy of its
  own (Configure -> Station sync). Runs a minute after you edit its stations in the
  Stations tab, and nightly at 04:15
- New action `moode.sync_stations` (for automations/scripts), with a report per box
- Syncing now also updates stations that changed on the source (stream, genre, country,
  logo), not only missing ones; logos are re-sent only when the source's logo changed
- On synced boxes, "built-in" follows the source box, so every copy shows the same count
- Renamed stations sync correctly (old name removed before the new one is added)
- Fast: logo changes are detected from the web server's file stamps, several at a time

## 1.3.1 (2026-11-20)

- Dashboard: a box that is offline keeps its place with a clear "is offline" message,
  instead of the page rearranging itself (the zone is recognised even while its sender is down)
- moOde 10: Volume type "Fixed (0dB)" is detected reliably (moOde 10 reports it directly);
  no need to set Volume control to Fixed by hand any more (needs a moOde release that
  reports it; 10.3.7 doesn't yet, so set Volume control to Fixed in the box's options there)
- Stations restore: clearer questions

## 1.3.0 (2026-11-20)

- Each box only gets the controls that fit its role: no room mode, room station or
  receiver switch on a sender, no station pickers on a zone's rooms. No more entities that
  are always "unavailable". Changing a zone updates the boxes whose role changed.
- Device pages show the moOde version (checked every 6 hours, so moOde updates show up)

## 1.2.1 (2026-11-19)

- Removes the library menu selects left behind by a 1.3.0 test build (never released)
- Tests: fixed the artist image URL check

## 1.2.0 (2026-11-19)

- FLACs tab: artist photos (from Deezer, cached on Home Assistant; falls back to one of
  the artist's album covers). Can be switched off per box: Configure → Music library
- FLACs tab: show artists as a list or a grid (remembered)

## 1.1.0 (2026-11-19)

- New **FLACs** tab on the moOde dashboard: the music library stored on your boxes
  - browse by artist, album (with cover art) and genre, with an A–Z bar
  - search artists, albums and songs; recently added albums
  - play, shuffle or queue an album, artist or genre, or shuffle everything
  - shows which rooms it plays in, with a small now-playing bar
- The Music tab's *Browse library* button opens the FLACs tab

## 1.0.3 (2026-11-18)

- Dashboard: newly starred favourites appear right away, and logo or name changes show
  without reloading the page

## 1.0.2 (2026-11-18)

- Song titles, artists and station names with "&" no longer show as "&amp;amp;"
- README: dashboard screenshot

## 1.0.1 (2026-11-18)

- Stations tab keeps your view (box, filter, search) when you star or unstar a station,
  instead of jumping back to the full list

## 1.0.0 (2026-11-18)

First public release.

- Discovery (zeroconf) and manual setup; one device per moOde box
- Media player per box with instant updates (MPD idle) and a 15 s fallback poll
- Multiroom zones: zone player, per-room Zone / Solo / Off, receiver mirroring, HA grouping
- Favourites (buttons with station logos), All stations, Recently played, per-room station
- Stations manager: check streams, bulk delete, favourite, edit (name, URL, logo), radio-browser.info search,
  backup / restore, sync between boxes
- Amplifier link per box (power, volume, input on the dashboard)
- Sleep timer, announcements with resume, Assist media search
- Repairs warnings (offline, no internet, receiver disabled) and diagnostics
- Self-building dashboard strategy `custom:moode-music`; card `custom:moode-stations-card`
- Blueprints: amps follow zone, doorbell pause, morning radio
