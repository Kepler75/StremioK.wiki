[Home](Home) › [Technical reference](Home#technical-reference)

# Subtitles

- **Made for your file:** subtitle addons are told the playing file's name, size and
  fingerprint (when the source gives them), as Stremio does. Kept with Continue
  Watching, so resuming asks the same. For a matched USB video the fingerprint is the
  OpenSubtitles hash of the file.
- **Languages:** every language OpenSubtitles uses is known by its 2- and 3-letter codes and its
  names. A file's own tracks' language is read however the TV reports it (`language`,
  `track_lang`, or broken JSON).
- **The order your language is looked for in:** a track built into the video (on as soon as it
  plays), an addon's (in their order; a source's own first), a USB drive's file, a YouTube
  caption; only when none has it is the second choice looked for, in the same order. A
  choice you made for a title wins over both. The second subtitle is the first addon subtitle in
  its language (none: the MKV's own text track, its text read by the file relay: /live/<id>/cues), and isn't shown when it's the language already at the bottom; *Off* in the
  subtitle languages turns both off for that title.
- **Formats:** SRT, WebVTT, ASS / SSA, SAMI, MicroDVD (23.976 fps unless stated), MPL2,
  TMPlayer, by content.
- **Styling:** italics, bold, underline and colors (SRT tags; ASS styles and `{\i1}`-style
  overrides) kept; no positions, karaoke or drawings. Overlapping lines show
  together.
- **WebVTT:** comments (`NOTE` blocks: some subtitle addons put the line their own banner
  overlaps there), `STYLE` and `REGION` blocks aren't shown; codes such as `&amp;` show as the
  characters they stand for.
- **Built-in tracks' timing:** the TV's player hands each line over at its time, so StremioK can
  hold it back (shown when playback gets there; a jump in between drops it) but not show it
  sooner. A built-in track picked on its own at the start is picked once more after a few
  seconds of playback: the TV can take the first pick without showing its lines.
- **Built-in tracks' names:** matched by language, skipping any the TV leaves out; plain
  subtitles beat SDH.
- **Subtitle files on a USB drive:** read in their own encoding: UTF-8, UTF-16, or old Windows
  ones told apart by their letters (Western, Central European, Cyrillic, Greek, Turkish, Hebrew,
  Arabic); an addon's file read with lost letters is read again that way (TextDecoder). Those next to a playing USB video are there as
  soon as playback starts (one that's your choice or language shows at once; the addons' join
  later without replacing it). For streams, a drive's subtitles come from its saved index (its
  files aren't read again), with a drive plugged in only; one already on the drive isn't offered
  for *⬇ Download*.
- **YouTube's automatic captions** show one line at a time.
- **A subtitle file** gets 20 seconds to arrive (some subtitle servers build the file when it's
  asked for); the video plays on meanwhile. Picked again while it comes, it isn't asked for
  again; another pick (or *Off*) stops it. The last 8 downloaded are kept while StremioK runs.
