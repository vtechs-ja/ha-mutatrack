# HA audio: Music Assistant, Snapcast, announcements

HA-side setup, not MutaTrack integration code. Written 2026-11-26 after a
session that checked the live instance; things marked *unverified* were not
seen directly.

## Goal state

1. Play music from Music Assistant (MA).
2. Use the HA server's sound card as a speaker.
3. HA announcements that duck and restore the music.
4. HA server as a Spotify Connect target.
5. (bonus) Synchronized multi-room audio.
6. (bonus) Per-room audio with independent sources.

Approach: MA is the hub; bring in other pieces only for something MA can't do.

## Current setup (live, 2026-11-26)

- **Music Assistant** add-on 2.10.13 on the HA machine (`192.168.50.242:8095`).
  Its bundled **Snapserver 0.34.0** is the one on the network
  (`d5369777-music-assistant`, `is_mass=true`). Streams: `default` and
  `Music Assistant - ma5c260a33b19a`.
- **The speaker:** one Snapcast client (`54105329-snapcast`) on the HA machine's
  sound card, connected on the MA stream. In HA, the MA player is
  `media_player.office_ma_homeboom_ma_snapcast` ("MA SnapCast"); the client is
  `media_player.54105329_snapcast_snapcast_client` ("HA SnapCast", from HA's own
  Snapcast integration). Two different things with similar names.
- **Announcements (goal 3):** `automation.system_power_annoucnement` calls
  `music_assistant.play_announcement` (`tts.piper`) on the MA player, with the
  pre-announce chime on and `announce_volume` following the player's volume
  (fallback 30). Confirmed on a real battery crossing 2026-11-26 and by hand
  with music playing: duck, announce, restore all fine. See
  `docs/ha-automations.md`.
- **Spotify Connect (goal 4):** the device advertises on the LAN as
  "HA Snapcast | Music Assistant" and appears as the MA player's source
  `Spotify Connect (HA Snapcast)`. It first failed ("Spotify can't play right
  now", skipping tracks) after being unused for a long time; **reconfiguring the
  plugin in MA fixed it** (owner, 2026-11-26). Likely stale credentials; the
  exact cause was not captured. If it recurs: reconfigure/re-login the plugin in
  MA first.
  **Announcement over Spotify Connect confirmed 2026-11-26** (hand test while an
  audiobook played at volume 0.66, `announce_volume` 66): worked, owner confirmed.
  The player entity briefly goes `idle` then back to `playing` around an
  announcement; that's normal.

## Leftovers and open items

- **VLC** (`media_player.vlc_telnet`, `vlc_telnet` integration) is no longer used
  by the announcement. The VLC app was stopped by the owner; the integration is
  still configured and can be removed. It remains a possible `tts.speak` fallback.
- **Stale Snapcast entities:** `54105329_snapcast`, `_2`, `_3` (unavailable) and
  `snapcast_client_2`, `_3`, `_4` (unavailable/off), plus two offline clients in
  `default` groups on the Snapserver. They come from HA's Snapcast integration and
  can be cleaned up; HA's Snapcast integration duplicates what MA already exposes.
- **Is the standalone `54105329_snapcast` add-on running?** Only MA's Snapserver
  was seen advertising. Not confirmed either way (Supervisor API refused the HA
  token).
- **Replacing Snapcast (not started):** MA has no local audio output on HAOS, so
  something must write to the sound card. Snapcast works today. Alternatives
  (Squeezelite/Slimproto, MA's native sync protocol, AirPlay) are *unverified*
  against 2.10.13; swap only after proving the replacement does sound-card
  output, sync and Spotify Connect.
- **Goals 5 and 6** untested; need to know what other speakers will be added.
- MA's own settings (providers, plugin config, logs) are not visible via HA;
  they need MA's API token or the MA web UI.
