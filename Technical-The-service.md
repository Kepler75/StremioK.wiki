[Home](Home) › [Technical reference](Home#technical-reference)

# The service

StremioK's service (`service/index.js`) does on the TV what a web page can't do on its own:
YouTube, USB drive listings, subtitle files and downloads, the phone page, AIOManager, and
repacking a live channel's choppy sound.

## Runtime and ports

- One file, Node core modules only, ES5 (the 2017 TV's Node is 4.x).
- **Sideloaded app:** a bundled `<tizen:service>` on `127.0.0.1:28099`, which the app
  (`js/ytplay.js`) starts when it needs it.
- **TizenBrew:** TizenBrew runs the same file inside its own Node service, on `127.0.0.1:28098`,
  and starts it when it launches StremioK. Since it then shares TizenBrew's process, every
  request is fenced off: a failure ends that one request, never the service. Separate ports let
  both installs live on one TV.
- **The phone page** listens on a second port, the service's plus 10 (28109, or 28108 under
  TizenBrew), on the TV's home-network address only, and only while a page is open.
- The home bar preview is a separate small service, `service/preview.js` (the sideloaded app
  only; see [Home bar preview](Technical-Home-bar-preview)).

## Who it answers

These checks keep web pages out (any page running in the TV's browser engine can reach a local
port). They are restrictions on requests, not proof of who is calling.

- **Every endpoint but `/health`:** the request must name the service by its local address
  (`127.0.0.1` or `localhost` with its port, so a page reaching it through a DNS-rebound name is
  refused) and carry no `Origin` header. StremioK's pages and the TV's player send none, while a
  web page's request always does. Under TizenBrew, TizenBrew's own pages
  (`http://127.0.0.1:8081`) may send theirs, and every TizenBrew module shares that address.
  A browser's pre-check (preflight) carries an `Origin`, so it's refused too. GET only.
- **USB, files and downloads** (`/fs…`, `/fsdl/…`) also need a token. The service keeps it in
  StremioK's private folder (`wgt-private`), and the app reads it and sends it. Where the app
  can't read it (on Tizen 6 the service keeps it in a folder of its own), an `X-StremioK`
  header is accepted instead, which a web page can't add without a pre-check. Under TizenBrew
  there's no private folder and so no token: these endpoints stay closed. Their answers carry
  no CORS header.
- **The phone page's controls, AIOManager and opening a live relay** (`/entry/…`,
  `/aiom/addons`, `/live/open`) need the token or the `X-StremioK` header. Under TizenBrew,
  where there's no token, the header is what's sent. The app sends the header only when it
  has no token: on the 2017 TV's engine an extra header might make it send an `Origin`.

## Endpoints

Each endpoint's parameters are described at the top of `service/index.js`.

| Family | Endpoints | What it does | Needs |
|--------|-----------|--------------|-------|
| Health | `/health` | "ok": the app waits for it before playing | nothing |
| YouTube | `/yt`, `/ytinfo`, `/ytsubs`, `/ytsb`, `/ytlist` | A video's HLS master; its audio languages, end screen, cards and chapters; its captions as WebVTT; SponsorBlock sections and DeArrow; searches, channels and playlists | local address, no `Origin` |
| USB drives | `/fslist`, `/fswalk`, `/fssub`, `/fshash`, `/fsfile` | A folder's listing; every video and subtitle file under a folder (the index); a subtitle file as UTF-8; a video's OpenSubtitles hash; a file served with ranges | + token or header |
| Network folders | `/dav/…`, `/smb/…`, `/dlna/…`: `list`, `walk`, `sub`, `mi`, `open`; `/smb/shares`, `/dlna/discover` | A folder's listing, index, subtitle file and details; a player's ticket; a server's shares; the media servers found | + token or header |
| Zipped subtitles | `/fsunzip` | An addon's zipped subtitle file (ZIP or gzip) downloaded and unpacked: 8 MB at most, 4 MB unpacked, never from the TV itself; from a ZIP, the episode's file by its name | + token or header |
| Network files | `/net/<ticket>/f`, `cues`, `dts` | A Digest, SMB or DLNA folder's file, for the player; an MKV's second subtitle's text; how its DTS conversion goes | its ticket |
| USB backup | `/bak/write` (a POST), `/bak/read` | The backup or logs saved to a drive; the backup read back | + token, header or the guide ticket |
| Downloads | `/fsdl/add`, `list`, `cancel`, `clear`, `space` | Downloads to a USB drive, and a drive's free space | + token or header |
| Phone page | `/entry/open`, `poll`, `close` | Opens, polls and closes the one-time page | + token or header |
| AIOManager | `/aiom/addons` | Reads an account's addons | + token or header |
| Xtream films and series | `/xtvod/list`, `/xtvod/find` | An account's newest titles and Search; a title's copies | + token or header |
| IPTV playlists | `/iptv/read`, `/iptv/m3u`, `/iptv/forget` | A playlist read and kept; its picked groups; its copies deleted | + token or header |
| Stalker | `/stalker/list`, `/stalker/link`, `/stalker/genres`, `/stalker/vod`, `/stalker/play` | A portal's channels as an M3U playlist; a channel's link to play; its genres; its films and series; a film's or episode's link, redirected to | + token or header (`play`: or the guide ticket) |
| TV guide | `/epg/load`, `/epg/get` | Reads a playlist's guide for your channels; their programs | + token or header |
| Download client | `/dlc/ask` (a POST) | Sends a magnet link to qBittorrent (its sign-in cookie, its address as Referer and Origin) or Transmission (its session id, Basic sign-in), or tests it | + token or the guide ticket |
| DRM | `/drm/license` (a POST) | Posts a Widevine channel's license request to its license server | + token or the guide ticket |
| File details | `/live/mi`, `/fsmi`, `/dav/mi` | A video's header: codecs, HDR, tracks | + token or header |
| Link check | `/live/probe` | Whether a source's link leads to a video, an error or a web page | + token or header |
| Live relay | `/live/open`, then `/live/<id>/…` | Checks a channel's sound and captions; relays it repacked, captions as subtitles | open: + token or header |
| File relay | `/live/file`, then `/live/<id>/f`, `cues`, `dts` | A file with its headers; an MKV's subtitle tracks left out, audio reordered or delayed, second subtitle's text, DTS converted | file: + token or header |

## YouTube

- **Resolving:** a YouTube page is resolved through YouTube's InnerTube API, from the TV, as the
  YouTube website does (no key, no account), and its HLS master served at `/yt`.
- **Quality:** playback first asks for 1080p when that resolution is available (in a wider
  picture, like a 2:1 trailer's 1920×960, the rung at or below it). The complete master is
  loaded separately to fill the **Video quality** menu, each quality named by its class, wide
  pictures too (1920×960 is *1080p*, 3840×1920 *2160p*). Picking a quality reopens the stream
  with a fresh YouTube session and a single-resolution master; **Auto** restores the full
  ladder. The player is stopped and given a moment before it reopens, since the TV's player
  often fails an open straight after closing a playing stream; if that first open still fails,
  it's retried once quietly ("Switching to 720p…"), then steps down a rung, then goes to Auto.
- **Tizen 6 headers:** YouTube's watch page often comes with more headers than a Tizen 6 TV's
  Node reads (an experiment's 7 KB header, 12 KB in all, over its 8 KB). The service then reads
  that answer itself, straight off the connection, and asks again for anything else it can't
  read (twice at most). That reader accepts only a complete answer: every chunk and its
  end, or its declared length.
- **Audio:** many videos carry AI-dubbed audio (every dub listed, none marked default, a dub
  often first), and switching tracks on such a stream right after it starts hangs the 2017 TV's
  player. The service keeps only the **original** audio, as the default (a stream with no track
  marked original is passed on as it is), and the app doesn't switch a YouTube video's audio on
  its own. Another language is another stream: `&lang=<code>` keeps that dub instead.
- **`/ytinfo`** gives the video's audio languages, the links on its end screen and cards (links
  to videos only) and its chapters, all read from the page already fetched. **`/ytsubs`** gives
  a caption track as WebVTT.
- **`/ytlist`** lists a search (`src=search:<words>`, `{term}` filled from `q`; `kind` videos /
  channels / auto / live, `sort` relevance / date / views / rating), a channel (`@handle`, link
  or `UC…` ID) or a playlist (link or `PL…` ID), about 20–30 items a page, with a `next` token
  for `page=`. Shorts are left out. `meta=1` adds the channel's or playlist's name, description
  and picture (and, for a channel, what it's streaming now) and joins up to 4 pages (120
  videos). `orig=1` gives titles in their own language: the same request is made again in Zulu
  (YouTube doesn't translate titles into it) and only the titles are taken from it.
  `brand=1` adds DeArrow's titles, asked per listed video, in parallel, waiting at most 4
  seconds (the rest come next time).
- **`/ytsb`** asks `sponsor.ajay.app` for a video's SponsorBlock sections and DeArrow title and
  thumbnail time by the first 4 characters of its id's SHA-256, as SponsorBlock's own
  extensions do: the answer covers every video sharing them, so the server isn't told which
  one.
- **Hosts:** YouTube's pages and API and `googlevideo.com` (the masters), over HTTPS, with every
  redirect checked against those hosts; `sponsor.ajay.app` for SponsorBlock and DeArrow. An
  answer other than 200 is an error.
- **Limits:** these YouTube and SponsorBlock requests go through one gate: 6 at a time, 40
  waiting (more are told it's busy), at most 600 started a minute, identical ones sharing one
  download (up to 16 waiting on it), each given 30 seconds from start to finish (and 15 s of
  silence). Answers are capped at 8 MB downloaded and 10 MB unpacked (no gzip bombs). Resolving a page: at most 2 at a time, a few waiting, 30 fresh
  a minute, kept 4 minutes. Lists: 60 fresh a minute, kept 10 minutes. SponsorBlock: 300 a
  minute, kept an hour. A request given up (screen left, player closed) drops its
  waiting work and a shared download nobody else waits for; a lookup already running finishes
  and is kept.

## USB drives and files

- Only folders under `/opt/media/<drive>/`: a path is resolved to where it really is and must
  stay inside the drive it was asked under. Links in a folder are listed as links and never
  followed or walked, and subtitle files, hashes and `/fsfile`'s files are read only through
  that check (a file is opened once, and served only if it's a regular file).
- A drive must be mounted (listed in `/proc/mounts`). Its free space is read with `df`, run
  directly with the drive as its argument, never through a shell, and without holding up the
  service.
- `/fssub` reads subtitle files up to 5 MB, in their own encoding (UTF-8, UTF-16, Windows-1250
  to -1256), as text for the page to read. `/fshash` reads a video's size and its first and last
  64 KB. `/fsfile` serves a file with ranges, for the 2017 TV's player, which can't jump
  well in a file straight from the drive.
- Bounded: 12 file lookups at a time for the whole service, 4 listings at once, and one drive
  walk at a time (the same drive asked again shares it; another is told the service is busy).
  A walk covers up to 5,000 folders and 20,000 files, 12 levels deep, and starts nothing new
  after 90 s.

## Network folders

- Requests go only to the folder's server, below its address; redirects are followed on the same
  server only, and the host rule of downloads applies.
- `/dav/list` reads one `PROPFIND` answer up to 2 MB within 20 s, 2,000 entries. `/dav/walk`
  covers up to 2,000 folders and 20,000 files, 12 levels deep, 4 listings at once, one walk at a
  time, and starts nothing new after 90 s. `/dav/sub` reads a subtitle file up to 5 MB, converted
  as `/fssub` does. SMB and DLNA: the same limits, 2 listings at once; SMB 4 connections, closed
  2 minutes unused, 8 MB a message, 15 s a request; DLNA 8 MB an answer, 8 s each.
- **USB backup:** only `StremioK/stremiok-backup.txt` and `StremioK/stremiok-logs-<date>.txt` on a
  mounted drive, 1.5 MB, written to a `.part` file, flushed, then renamed.

## Downloads

- One at a time, up to 50 in the list, into a `….part` file renamed when complete.
- A dropped connection (or 60 s of silence) is picked up where it stopped, with a range request
  where the server allows it, up to 5 times, waiting 5 s, 15 s, 30 s, 1 min, then 2 min.
- A resumed answer must start exactly where the partial file ends (its `Content-Range`), for the
  same file (`If-Range`, with the ETag or date the download began with); otherwise it starts
  over. The finished file must be the declared size.
- That ETag or date is kept in StremioK's own folder (the last 64 downloads), never on the
  drive, where a prepared file could lead elsewhere. The partial file's size is read only from a
  regular file, not through a link.
- Checked before it starts: the drive's free space (with 50 MB to spare) and, on a FAT32 drive,
  the 4 GB file limit. The partial file and the finished one must be regular files, not links.
- A streamed playlist (HLS or DASH, by its type or its first bytes) isn't a file: refused.
- Links over HTTP(S) only, never to the TV itself: loopback, unspecified and link-local addresses
  however they're written (`localhost`, `127.…`, `2130706433`, `0x7f…`, `::1`,
  `::ffff:127.0.0.1`, `169.254.…`), checked again on the address a name resolves to when
  connecting. Home-network addresses (a NAS) are allowed. HTTPS checked against the bundled
  `service/cacert.pem`.
- The list is kept in the service's memory; the app keeps its own copy and adds again what the
  service no longer knows after a restart. One that had already finished (its file on the drive
  at its size, no partial file left) is taken as done, not downloaded a second time.

## The phone page

The TV asks the service to open a page (`/entry/open?what=…`), polls it (`/entry/poll?t=…`) and
closes it (`/entry/close?t=…`). At most 2 pages are open (another closes the oldest), 12 opened a
minute. Each page has a random 128-bit code in its address, takes one entry (8 KB
at most), and closes after 5 minutes, or 30 seconds without the TV polling it. Its port takes 8
connections at most, 20 seconds each (10 s of silence). See
[Typing, or sending from your phone](Guide-Getting-around#typing-or-sending-from-your-phone).

## AIOManager

`/aiom/addons` reads an account's addons with AIOManager's Hydra API (`GET <address>/hydra/addons`,
the API key sent as `X-API-Key`), up to 2 MB, within 20 seconds in all, and keeps at most 500.
It follows up to 4 redirects on the same server only (HTTP to HTTPS, not back): the key goes
nowhere else. It then registers StremioK (`POST <address>/hydra/register`, best effort),
which is its card in AIOManager's Connections. Nothing else is written to AIOManager. Done in
the service: an instance answers only its own web addresses. The same host
rule as downloads applies.

## Live relay

`/live/open` looks at the start of one of a channel's segments (up to 1.5 MB), or a raw stream's
first 1 MB, for AAC sound cut mid-frame. If it is, it returns a relay link that
passes the picture as it is and repacks the sound into whole frames, each with its own time (a
raw stream as it comes, `/live/<id>/t`). At most 4 relays, each dropped after 5 minutes unused;
playlists up to 1 MB and segments up to 32 MB, 20 seconds each. The channel's own headers are passed on, and the same host rule as
downloads applies.

**HLS through StremioK's service** (Settings › Playback › Seeking & buffering, or hold OK on a
source › *Play through StremioK's service*): an HLS source opens the relay without the look
(`&force=1&fix=0`), so every playlist and piece is fetched with its headers. *Sources that need
headers*: those with their own User-Agent, Referer or Cookie; *All HLS sources*: any `.m3u8`.
Not YouTube, DRM or USB files. A film's (`&film=1`) keeps every link it named (a live channel's,
its last 400), relays keys, init sections and encrypted pieces, asks a byte range as one, and
is dropped after 3 hours unused. If the service doesn't answer, the source plays as
it is.

**File details** (`/live/mi`, `/fsmi`, `/dav/mi`): the playing source's header only (MKV, MP4),
in byte ranges: 16 MB, 10 reads, 20 s at most, two at once; redirects as the file relay's.

**Link check** (`/live/probe`): a source's first KB, asked as the player would (its headers,
redirects), 8 s at most: an HTTP error or a web page ends that source's start at once.
A web page sent to the file relay instead of the file is refused there too.

**Files through StremioK's service** (`/live/file`, `/live/<id>/f`): a non-HLS source needing
headers the TV's player can't send (Origin, Accept, Accept-Language; any, under TizenBrew), or
asked for by hold OK. Each request goes on with its headers and byte range; redirects into your
home network follow *Local-network links from internet addons*.

**Many subtitle tracks** (`&blank=1&keep=`): an MKV goes through the file relay as *Leave out
other subtitle tracks* says, others' IDs Void, yours and your audio first, nothing moved. None of
yours in it: as it is.

## DTS conversion in the file relay

`/live/file?…&dts=pcm|ac3|ac351[&dtsTrack=n]` (and `/net/<ticket>/f?p=…&dts=` for an SMB share's or a
media server's MKV): the MKV's DTS track (the one asked for by its place among the audio tracks,
else the first DTS one) is converted as the file passes; `/live/<id>/dts?n=` (`/net/<ticket>/dts`)
says how it goes (`dtsState`: the decoder, the rates, the realtime factor, how far it got, errors,
the `[dts]` log lines after `n`).

- **Nothing changes size.** Each of the track's blocks (SimpleBlock or BlockGroup) is replaced in
  its own bytes by a SimpleBlock (the same track number and time, a keyframe) holding the new
  sound, the rest of its room a Void element. Every offset stays the file's — SeekHead, Cues,
  cluster sizes, `Content-Length`, the player's byte ranges — so a jump works as for *Leave out
  other subtitle tracks*: a range is read from the cluster at or before it (`blankFrom`; from the
  Cues, 64 MB back at most; further, or with no cluster listed, the reader goes on to the next
  cluster's start and makes the track's blocks before it Void, never DTS where the track list
  says PCM). A range ending inside one of its blocks is read 256 KB further, so that block comes
  out converted as it does in the next range.
- **The track list** (Tracks) is rewritten to the same length: the DTS track's entry gets
  `A_PCM/INT/LIT` (16 bit, 2 channels, its rate) or `A_AC3` (2 or 6 channels, 48 kHz), without its
  CodecPrivate, ContentEncodings, DefaultDuration, CodecName, CodecDelay and SeekPreRoll; the
  entry goes first among the audio ones; a CRC-32 and the left-out subtitle tracks' entries make
  room. Too long still: grown into a Void right after the list (mkvmerge leaves about 1 KB), else
  FlagLacing and other defaults, its Name, finally its TrackUID left out.
- **PCM's rate is what fits the DTS's room** (16-bit stereo is 4 bytes a sample, DTS has a fixed
  bit rate): 48 kHz over 1536 kb/s, 44.1 kHz for 1509–1536 kb/s (a Blu-ray's DTS, a DTS-HD MA
  core: the extension's bytes aren't counted on), 22.05 kHz for 768 kb/s. Down-sampled by linear
  interpolation after the DTS subbands above the new Nyquist are zeroed (no aliasing). **AC-3:**
  48 kHz (or the DTS's 44.1 / 32 kHz), 192 kb/s (less only where that doesn't fit), one 1536-sample
  frame in the block where its last sample is (fixed lacing for two), its time its first
  sample's less the encoder's 256-sample delay; the blocks between: Void. **AC-3 5.1**
  (`ac351`): a DTS of 3 channels or more is decoded as 5.1 (L C R Ls Rs LFE, AC-3's order; the
  LFE interpolated as FFmpeg does; a center surround split into both surrounds) and encoded 3/2
  with LFE (no coupling) at 640, 448 or 384 kb/s, the most that fits: 448 for a 1536 kb/s DTS
  and a DTS-HD MA's 1509 kb/s core (1792 bytes in ~2012). A 768 kb/s DTS has no room for a 5.1
  frame: stereo AC-3 then (`why51` in the state and the log). It costs about twice the CPU of
  stereo AC-3 (Node 4's asm.js on x86: ~15× realtime against ~30×).
- **The same bytes whichever request reads them:** a block's output depends on its own time only
  (its start put on the DTS frames' 512-sample grid — the grid's phase the track's first block's,
  so a track starting half a frame in doesn't land on the grid at random; the resampler's count of output samples and
  the AC-3 frames' places are worked out from there), so a range read after a jump fits the bytes
  the player already has. Only the first frame after a fresh start differs in its sample values
  (the decoder's history), never in size.
- **Header-removal compression** (mkvmerge's, ContentCompAlgo 3) is put back before decoding;
  zlib-compressed or encrypted tracks, DTS without a core (DTS Express, lossless-only), 14-bit or
  little-endian DTS: not converted (said why).
- **The decoder** (`service/vendor/src/dts_core.c`, from FFmpeg 6.1's `dca_core`, LGPL 2.1 or
  later): the DTS core only — the XCh / XXCh / X96 / XLL extensions and DTS-HD's substream are
  skipped —, mixed down to stereo in the subband domain before the synthesis filter (two
  QMF banks instead of six; L + 0.707 C + 0.707 Ls, R + 0.707 C + 0.707 Rs, LFE left out, scaled
  so it doesn't clip). The AC-3 encoder (`ac3_enc.c`, after FFmpeg's `ac3enc`): stereo 2/0,
  no coupling or block switching, a float MDCT, A/52's bit allocation. Built freestanding with clang to
  WebAssembly (`dts.wasm`, MVP features only, so Node 8's V8 takes it) and with binaryen's
  `wasm2js` to asm.js (`dts.asm.js`, ES5) for a Node without WebAssembly (`build.sh`). Checked
  against FFmpeg: stereo 103.9 dB SNR, 5.1 mixed down 108.1 dB against FFmpeg's own downmix;
  WebAssembly and asm.js give the same bytes.
- **Speed** (one core of a 2020s x86 PC): WebAssembly 150× realtime for PCM, 80–90× for AC-3
  (Node 8 and 22); asm.js on Node 4 35–48× (PCM) and 30–34× (AC-3). A TV's ARM core
  (Cortex-A73/A76) is some 4–8× slower: about 5–10× realtime with asm.js, 15–35× with
  WebAssembly. Under 1.2× after 20 s of sound, it's given up (the app moves on).
- **Instances:** 3 at most, ever, taken in turn by the requests (one unused for 3 s is free):
  a new asm.js instance for every request made Node 4's V8 stop optimizing it after about 35
  (2× realtime).
- **Not under TizenBrew** (its service is `index.js` alone, without `service/vendor`): said why.
- **Which Node a TV has:** Tizen 3 (2017) has Node 4 (no WebAssembly: asm.js); which one Tizen
  9 / 10 (2025–2026 models) bring wasn't known when this was written: the first `[dts]` line
  says (`Node vX (arm, V8 …), WebAssembly: yes|no`), and the right build is taken either way.
- **Logs:** the service's `[dts]` lines (Node version, WebAssembly yes / no, the decoder ready,
  the track, the realtime factor every 30 s, errors with their stack) are kept (400) for the app.

Closed captions (CEA-608 in H.264, HEVC or MPEG-2 pictures) at a segment's start: the look reads
the whole segment, up to 8 MB. Asked for (`&cc=CC1-en`; `&fix=0`: sound as it is), the relay adds
a WebVTT subtitle track per channel; a plain playlist goes under a quality list of its own.

- **One download** per segment for picture and captions (kept 30 s for the other, two at a time,
  up to 8 MB); captions kept for the latest 30 segments.
- **Cues** in showing order: a pop-on caption from when it shows; roll-up, one per finished line
  with the lines above; one still on at a segment's end goes on in the next.
- **Timing:** the picture's own clock (`X-TIMESTAMP-MAP`).

## Every request

- An answer within 60 seconds (504 otherwise), except the USB and download endpoints, which
  have bounds of their own.
- At most 64 connections at once.
- A request line up to 2 KB (8 KB for adding a download, whose link can be long).
- Answers say `Cache-Control: no-store` and `X-Content-Type-Options: nosniff`.
