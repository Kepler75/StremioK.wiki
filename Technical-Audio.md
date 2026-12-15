[Home](Home) › [Technical reference](Home#technical-reference)

# Audio

- **Quick (no wait):** the track is picked as soon as the stream is ready, before it plays, and
  the opening seek (the resume one, or to the start) loads that track's audio, so it starts in
  your language with no extra buffering; a track you switch to later reloads at once.
- **Safe, waits 3 / 6 / 10 seconds:** the track is picked once playback runs, then its audio is
  reloaded 6 seconds back (a moment of buffering; the player restarts at the next keyframe, so
  reloading at the same point skipped a few seconds). That reload never comes sooner than the
  time chosen after the stream starts (or resumes) or after a jump, for every switch: the 2017
  TV's player can crash on a jump made right after another (*10 seconds* is what it needed; a
  newer TV may do with less). The track itself switches at once.
- Live streams always switch the Safe way (they can't seek).
- A track already playing in your language is kept, even where the file has another track in it
  first (English, then English commentary).
- Switching in the menu also reloads 6 seconds back, so nothing is skipped (with *Safe*, in its
  first seconds after a start or a jump the track switches at once and the reload follows when
  they're up; a jump of yours meanwhile does that reload itself).
- A series' episode without a choice of its own takes the one made last in that series, by its
  language, the same channel count preferred.

## DTS converted on the TV

Samsung's TVs from 2018 on (Tizen 4 and later) neither decode DTS nor pass it on: a DTS track
plays silent. *Convert DTS on the TV* (Settings › Playback › Audio: **PCM**, AC-3, Off) has the
service convert it as the file passes (see [the service's](Technical-The-service#dts-conversion-in-the-file-relay)).

- **When** (`dtsCheck` in `js/player-core.js`): once a source opened (the TV's track list known),
  the track that will play (player-audio's pick, `P.audioToPlay`: your language's, DTS only where
  the language has nothing else) is DTS by the file's header or the TV's fourCC, on Tizen 4+, a
  file (not live, YouTube or DRM). TrueHD isn't converted.
  A TV that lists no audio track at all (it may leave out one it can't play) has the MKV's own
  track list read instead: its default audio track (else its first), when DTS, is converted the
  same way; `[dts]` logs what the TV listed and the file's tracks.
  A TV that lists other tracks leaves the DTS ones out all the same (the S92H): `dtsHidden` is
  the file's DTS tracks no TV track matched (`P.fileTracks`; unmatched, by count). Those in a
  wanted language ahead of the first one the TV lists (`P.audioMissingLangs`: your choice for
  the title or series, then the first and second language) are converted by themselves; with no
  language set, the file's default when it's one of them and no TV track has its language.
  *Audio track* lists them too (`P.dtsHidden`, labeled by `dtsLabel`), and choosing one is
  `P.dtsChoose`: opened again where it is, that track converted; the choice remembered by
  language (`index: -1`). A converted track's label adds *DTS → … (converted on the TV)*.
- **How:** with a streaming server that converts (`Stremio.convertUrl`, Convert on): that server,
  as for a source the TV refused. Otherwise an MKV link (`canDelay`) or a share's / media
  server's MKV (`/net/…`) is opened again at the same place through the service with
  `&dts=pcm|ac3&dtsTrack=<its place among the audio tracks>`, that track first in the audio order
  (`_audioOrder`). The file's header is read for the mapping when it wasn't (6 s at most; else the
  TV's order). Choosing a track in the menu converts it when it's DTS, and stops converting when
  it isn't (`dtsFor`). 5 s are buffered before it plays (unless *Buffer* says otherwise).
- **Watched** (`dtsWatch`): `/live/<id>/dts` (`/net/<ticket>/dts?p=…`) every 3 s: the service's
  `[dts]` log lines copied into Diagnostics › Logs (source `dts`, each starting `[dts]`), what
  the TV lists (`getTotalTrackInfo`: the new track first?), whether a sound track is active after
  8 s, the realtime factor and how far ahead of the picture it has converted every 30 s.
  It fails — the service couldn't (not an MKV, no DTS core, no room, no decoder), it's slower
  than 1.2× realtime after 20 s of sound, it didn't start in 25 s, or no sound track plays —:
  said, and the next source (as a source that didn't start). The player's tags and Stream info
  say *DTS → PCM (converted on the TV)*.
