[Home](Home) › [User guide](Home#user-guide)

# Subtitles and audio

## Where subtitles come from

- **Your subtitle addons** (SRT / VTT), told which file is playing, so OpenSubtitles can put
  the ones timed for that exact release first. A zipped file is unpacked by StremioK's service;
  from a season's ZIP, the playing episode's file.
- **The source's own:** some stream addons send subtitle files with each source; they're listed
  first, "with this source".
- **Tracks built into the file** (MKV and the like), and a live channel's
  [closed captions](Guide-IPTV-and-radio).
- **A YouTube video's captions:** the uploader's ("YouTube"), then YouTube's automatic ones.
- **Your USB drive:** subtitle files on a plugged-in drive for this movie or episode, for any
  source (*Your USB drive · Film.es.srt*), after the addons': those next to a matched video, and
  ones matched when the drive was indexed (see [Your USB drive](Guide-Your-USB-drive)). One made for
  another release may need [Timing](#timing).

## Choosing

- Tracks are grouped by language ("en", "eng" and "English" are one), with regional tags such
  as `es-419` kept. Within a language: your addon order, each addon's best match first.
- Your **default language** (Settings › Playback › Subtitles) turns one on by itself: the
  file's own first, then an addon's. Nothing in it: your **second choice**, the same way.
- **Green** (or *Subtitles* in the DOWN menu) picks a language, then a track. A slow one says so
  ("Loading subtitles… 8 s"): there's no need to pick it again. Your choice for a
  title, its timing included, is remembered (the last 50 titles). With *Only my languages* on
  (Settings › Playback › Subtitles), it lists just yours; *Other languages* at the end has the
  rest.
- **A second subtitle** (Settings › Playback › Subtitles; *Off* by default): a second language at
  the top of the screen, same style and timing (Green › *Second subtitle* while playing). None from an addon: the MKV's own, through StremioK's service.
  A language with several copies (in the file, next to it, an addon's): pick one there.
- **After a jump back** (Settings › Playback › Subtitles; *As they are* by default): watching
  without subtitles, *Show them for that bit* turns your language's on after a jump back, until
  you're back where you were.
- **Skip lines with** (Settings › Playback › Subtitles): lines with one of your words aren't
  shown, from any track: `OPENSUBTITLES` (the site's ads), `.SRT` (a line that's just a file
  name).

## Timing

- Shift subtitles earlier or later by 0.1 s, 0.5 s, 1 s or 5 s (*Timing* in the subtitle menu,
  or keys 1–3); each press says where it is ("Subtitles: +5.5 s (later)").
- **Sync by ear**, for a subtitle file: *Press when you hear it* shows the next line coming up;
  press OK the moment it's said. *Pick the line being said* lists the lines around now; choose
  the one you're hearing. Either way it's remembered, and the steps fine-tune it.
- Tracks built into the file can only be made later, not earlier.

## Look

Size, color, background, edge, position, font and bold are in Settings › Playback › Subtitles › *Appearance* (keys
4–9 change position and size while playing). While the progress bar is on screen, the line
moves up above it.

## Audio

- A **preferred** and a **second-choice language** (Settings › Playback › Audio) pick the track.
  A track already playing in your language is kept.
- **Switching to it:** *Quick* (the default) picks the track before the video starts; *Safe*
  waits a few seconds and reloads, for files where Quick names your language but you hear
  another (see [Troubleshooting](Troubleshooting-Audio-and-subtitles)).
- **Red** (or *Audio track* in the DOWN menu) lists the tracks by language, with channels and
  codec. Choosing the ticked track again re-applies it if the TV didn't follow a switch. One
  chosen while paused or jumping changes once the video plays on (the TV can't switch then).
- Your choice is remembered per title; a series' next episode takes the one made last in that
  series.
- **Audio delay** (end of that list, MKVs; ◀ ▶): ±500 ms, per title, via StremioK's service.
- **DTS on TVs from 2018 on** (Settings › Playback › Audio › *Convert DTS on the TV*): Samsung's
  newer TVs play no DTS. An MKV whose sound is DTS (no other track in your language) is opened
  again through StremioK's service, which converts the DTS on the TV itself: stereo PCM (the
  default), AC-3, or *AC-3 5.1* for a soundbar or receiver on HDMI ARC. The player's tags say
  *DTS → PCM (converted on the TV)*. Only the DTS core is used (DTS-HD's extras left out); a
  768 kb/s DTS leaves PCM at 22 kHz (AC-3 sounds better) and turns AC-3 5.1 into stereo AC-3. If
  it fails or the TV is too slow, you're told and the next source plays. Internet MKV links, SMB
  shares and media servers; not USB drives, WebDAV folders or TizenBrew.
- **DTS tracks the TV leaves out** of its list are added to *Audio track* from the file, marked
  *DTS → PCM (converted on the TV)*. When your language's track is one of them, it's chosen and
  converted by itself.
- **An audio file next to an MKV** (`Film.eng.ac3`, `.eac3`, `.aac` or `.mka` beside `Film.mkv`, on a USB
  drive or a network folder) is one more track, *Next to the file*.
- **Under TizenBrew** only a file's first audio track plays: see [Installing](Installing#tizenbrew-has-no-tv-player).
