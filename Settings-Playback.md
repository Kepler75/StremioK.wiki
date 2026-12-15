[Home](Home) › [Settings reference](Home#settings-reference)

# Playback

## Audio

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Preferred language* | **Default (first track)**, a language | The audio track picked when there's one in it. |
| *Second choice* | **none**, a language | Picked when there's none in the preferred language. |
| *Switching to it* | **Quick (no wait)**, Safe: waits 3, 6 or 10 seconds | Quick: before the video starts; Safe: once playing, reloading 6 seconds back. Live streams: always Safe. |
| *Convert DTS on the TV* | **PCM (stereo)**, AC-3 (stereo, 192 kb/s), AC-3 5.1 (448 kb/s), Off | TVs from 2018 on (not shown on the 2017 TV, which plays DTS): an MKV whose sound is DTS is converted on the TV by StremioK's service. A streaming server that converts is used instead. Not under TizenBrew. See the [user guide](Guide-Subtitles-and-audio#audio). |

## Subtitles

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Default language* | **Off**, a language | Turns a subtitle on by itself. |
| *Second choice* | **None**, a language | When nothing is in the default language (not with Off). |
| *Second subtitle (at the top)* | **Off**, a language | A second language at the top of the screen at the same time. |
| *Only my languages* | **Off**, On | The subtitle menu lists only the three languages above, and tracks that don't say their language. |
| *Skip lines with* | **none**, your words, separated by commas | A line with one of them (or part of one, any case) isn't shown. |

Variants (*Spanish (Latin America)*, *English (UK)*…), here and in Audio: theirs first, then any.

**Appearance** (a page of its own, from Subtitles):

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Size* | Small, **Medium**, Large, Extra Large | |
| *Color* | **White**, Yellow, Cyan, Green | |
| *Background* | None, **See-through box**, Solid box | |
| *Edge* | **Drop shadow**, Outline, None | |
| *Position* | Lower, **Bottom**, Raised, Higher | Lower is close to the screen's edge; Raised is above a widescreen film's black bars. |
| *Font* | **the TV's**, Roboto, Atkinson Hyperlegible, Nunito, Cousine | |
| *The file's colors* | **Off**, On | A file's own colors instead of *Color*. |

## Skipping

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Intros, recaps and previews* | **Ask**, After 5, 10, 15 or 30 seconds | Ask shows the *Skip Intro* prompt; a countdown skips on its own, with Cancel. |
| *Next episode* | **Ask**, After 5, 10, 15 or 30 seconds | At the credits: the prompt, or the next episode after a countdown, with Watch Credits. |

## Seeking & buffering

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Seek step* | 5, **10**, 15, 30 seconds | How far LEFT / RIGHT jump; FF / REW three steps. |
| *Buffer* | Fastest (1 s), Fast (2 s), **Normal (the TV's own)**, More, Most | Loaded before starting and after running dry. Fast, Fastest: sooner after a jump. |
| *After a jump, wait* | **Off**, 250 ms to 2 s | Plays on that long after landing. |
| *After a long pause* | Buffer while paused, Play straight on, **Reload at the same place** | Paused 20 s or more. Buffer: loads once you're back, plays when ready. |
| *After a long pause, go back* | **Off**, 1, 2, 3, 5, 10 s | Plays from a little before where it paused. |
| *Read the file's details* | **USB drives only**, All files, Off | Codec, HDR, tracks: Stream info. |
| *Leave out other subtitle tracks* | Always, More than 5 (**2017–18 TVs**), After a jump, **Never** | MKVs with many can stutter: through the service, your languages' only (none: the first). |
| *Addon links that redirect* | **Open the link they lead to**, As the addon gives them | Torrentio's: straight to the debrid service. |
| *HLS through StremioK's service* | Off, **Sources that need headers**, All HLS sources | The service sends headers the player can't. |
| *USB files through StremioK's service* | Always (**2017–18 TVs**), **Over 2 GB only**, Never | Older TVs can jam resuming a file straight from the drive. |

## Player screen

| Setting | Choices | What it does |
|---------|---------|--------------|
| *BACK while a video plays* | **Leave at once**, Press twice, Hide the progress bar, or leave | Twice: the first asks; again within 3 s leaves. The bar: showing, only hidden (not while loading). |
| *Time shown* | **The length, and when it ends**, What's left, Both, Just the time of day | What's left: −42:10 on the bar. |
| *Progress bar on screen* | **4 seconds**, 8 seconds, Always | |
| *Clock on screen* | **With the progress bar**, 8 seconds, Always | Time of day, top right. |
| *While paused* | **The progress bar**, The title's details too | Logo, episode, synopsis, time left |

## Live TV

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Live TV behind the menus* | **Off**, On | BACK keeps a live channel playing behind Home. |
| *Reconnect live channels* | Off, **A few times**, Keep trying | A channel that drops opens again: 3 times in 5 minutes, or always (BACK stops it). Off: it closes. |

## Source ranking

Everything that decides which source plays: the order on this page, with two pages of their own
for what's left out and what *▶ Play* does. Their rows sum up what's set.

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Played before first* | **On**, Off | Sources that played for this title (or, for a series, like its recent episodes') come first. |
| *Filters ›* | a page (below) | What's left out, or sent to the bottom. |
| *When you press Play ›* | a page (below) | Whether the list shows, and what happens when a source doesn't start. |
| The criteria, in order | ▲ / ▼ to move, OK to turn on or off | What orders the sources (see [The criteria](#the-criteria)). *Restore defaults* puts them back. |
| *Addons* (Feed sources) | ▲ / ▼, OK to turn off | The addons that give sources, in the order they're asked. One turned off isn't asked. |

**Filters:**

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Sources the TV can't play* | **Shown**, Hidden | Shown: dimmed at the bottom. Hidden: left out (a line says how many); where-to-watch apps stay. |
| *Movies' sizes* / *Series' sizes (an episode)* | *Smallest* (100 MB to 2 GB), *Largest* (2 GB to 80 GB), *Most per hour* (1 GB to 10 GB an hour); **no limits** | Sources outside a limit move to the bottom, never picked on their own ([Size limits](#size-limits)). |
| *Hide sources with these words* | **none**, your words, separated by commas | Sources with one in their name, description or file name (whole words: CAM, HDTS, a language) move to the bottom, never picked on their own. |

**When you press Play:**

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Skip the source list* | **Off**, On | On: *▶ Play*, OK on an episode and *▶ Play SxEx* play the top source once the addons answer (none playable: the list). The remote's ▶ Play key always does. |
| *The next source if one doesn't start* | **On**, Off | A source refused, or not started in 45 seconds, gives way to the next (up to 3 more); Off: back to the list. Not live channels, YouTube or USB files. |

### Size limits

*Most per hour* goes by the title's length: 3 GB an hour allows a 2-hour film up to 6 GB and a
45-minute episode up to 2.25 GB. A source outside a limit says why (*over 20 GB*, *4.1 GB an
hour, over 3 GB*). A source without a size, or a title without a length (for *Most per hour*),
isn't held to them.

### The criteria

In their default order, all on except the last:

1. **Resolution (high to low):** at the top, the list is grouped by resolution.
2. **Not yet cached last.**
3. **Release type:** remux > Blu-ray > web > unknown > TV rip, CAM far below.
4. **HDR before SDR.**
5. **Seeders (high to low):** the count a torrent source states (Torrentio's 👤 123); sources
   that don't state one keep their order.
6. **Feed sources order:** your addons' order (below).
7. **Each addon's own order:** right after *Feed sources order*, each addon's list as it gives
   it, one addon after another; above it, the addons' lists interleave.
8. *Cached before unknown* (off).

## Formats

What plays on this TV, learned as you watch. It starts empty; each source you play adds its
**video profile** (resolution, codec, bit depth and HDR: *4K · HEVC · 10-bit · HDR10*) and its
formats (video codec, 10-bit, HDR / Dolby Vision, audio, file type). Sources with a format
marked *Not working* sit at the bottom of the list, and ▶ Play best and the next episode skip
them.

| Setting | Choices | What it does |
|---------|---------|--------------|
| Each row | **Working**, Not working | *Working* once a source with it has played a few seconds, *Not working* after failing with two different files. OK switches it by hand. |
| *Mark "Not working" automatically* | **On**, Off | Off, failed starts aren't recorded; what's marked stays. |
| *Resolutions* | 4K, 1440p, 1080p, 720p, SD, Unknown: **Allowed**, Not allowed | A resolution not allowed sends its sources to the bottom at once. |
| *Forget all formats* | | Starts over (the resolutions stay as you set them). |

## Private viewing

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Private viewing* | **Off**, On | On, what you play isn't recorded (see [Privacy](Privacy#private-viewing)); StremioK's name shows in outline. UP › *◐ Private*: for what's playing. |
