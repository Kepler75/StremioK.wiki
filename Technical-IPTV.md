[Home](Home) › [Technical reference](Home#technical-reference)

# IPTV

## Playlists

- **Names:** after its file (`…/sports.m3u8`: *sports*; *sports (2)* when another playlist
  already has that name). A link without a file name (an Xtream `get.php` one), or a name
  cleared with *Rename*, takes the playlist's own `#PLAYLIST:` / `playlist-name="…"`, else its
  server.
- **Radio** is recognized by `radio="true"`, `tvg-type="radio"`, a `group-title` containing
  "radio", or an audio file extension (`.mp3`, `.aac`, `.ogg`, `.flac`, `.m4a`).
- **Sports** counts only `tvg-type="sport"` / `"sports"`, not a group's name.
- **Guide only** (`tvg-type="guide"`): an `#EXTINF` with or without a link, kept for its guide
  (in no row, no sources). OK on a program: the guide's original title and year (a `<category>`
  like `The Book ThiefDrama / 2013 / 7.6`), else its title, looked up on TMDB (with your key,
  Spanish titles too), else Cinemeta (original titles only). One sure match (the same name, and
  the year when known) opens its page; anything else, a show included, opens Search.
- **Size:** each playlist is downloaded up to 20 MB and keeps its first 30,000 channels
  (*Largest playlist on the TV*: up to 100 MB, 150,000). On a TV the service downloads an M3U or an
  Xtream account's live channels (`player_api.php`, written as its `get.php` lines) up to 250 MB,
  keeps it with its groups, and hands over only those picked (*Channel groups*, or ticked on a
  one-time phone page: `/entry/give?kind=groups`); if it can't, the TV reads it itself. Big ones
  are read in chunks, with a count ("Reading playlists… 12,000 channels"), so the remote stays
  responsive. Copies are saved in the TV's database.
- **Duplicates:** a channel listed twice is shown once only when it's exactly the same (link,
  name, group and headers). *Merge duplicate channels* matches names with the country prefix
  and quality words (HD, FHD, 4K, HEVC, backup…) left out, in the same country (its group's or
  name's prefix); the sources are ordered 4K, FHD, HD, the rest, SD, backups last.
- **Catch-up:** `catchup` (or `catchup-type`) `xc` (Xtream `timeshift` links, in the server's
  time: its `server_info`, or *Catch-up time*), `default` / `append` (`catchup-source`, with
  `{utc}`, `{start}`, `{end}`, `{lutc}`, `{duration}`, `{offset}`, `{Y}{m}{d}{H}{M}{S}`, `${…}`
  too), `shift` (`utc=` / `lutc=`) or `flussonic` (`-ts`); `catchup-days` (or `timeshift`,
  `tvg-rec`), 3 when it says none, 31 at most; on `#EXTM3U` for every channel. A Stalker portal's
  (`tv_archive`): its program found in the portal's guide, its recording asked for when played.
- **Dividers:** a name with no letter or digit, or a heading between runs of `#`, `=`, `-` or
  `*`, isn't a channel.
- **Auto-refresh:** checked every minute, counted from the oldest playlist's download (a saved
  copy's too) and from the last try. It waits while something plays, or StremioK is
  in the background; its guides are read again at once (`&force=1`).
- **Headers:** a channel's User-Agent and Referer (`#EXTVLCOPT:http-user-agent=` /
  `http-referrer=` or `http-referer=`, the same `#EXTINF` attributes, `#EXTHTTP:{…}`, or after
  a `|` in its link: `…m3u8|Referer=…`) and its Cookie (`#EXTHTTP:{"cookie": …}`, or after the
  `|`) are applied where the TV allows it (these three only, printable, within a sane length,
  an addon's `proxyHeaders` too): by the TV's player, the service's reads and its relay, not
  downloads. They follow the channel when you switch sources.
- **Films in a playlist:** a link to a file (a video file's name, an Xtream `/movie/` or `/series/`
  one) plays as a film from the start. A DASH or HLS link (not an Xtream `/live/` one) has its
  manifest read as it opens (with the channel's headers, through the service when it has some):
  DASH `type="static"` (or none), HLS `#EXT-X-ENDLIST` or `#EXT-X-PLAYLIST-TYPE:VOD` (a master
  playlist: its first variant's) make it a film, seekable once known.
- **Configuration files:** a line an addon link, playlist link or OMDb / TMDB / MDBList key (what any
  StremioK imports), and `#!stremiok <kind> <JSON>` lines, comments to an older one: `playlist`
  (a playlist's name, guide link, off), `stalker` (a portal: its address, MAC, name, groups) and
  `store` (one of the settings StremioK keeps, from a fixed list; integrations merged, without
  Trakt's). An export is posted to the service (`/entry/give`) for a one-time phone page with
  *Copy* and *Download*; the import's phone page takes a link, or the file chosen on the phone or pasted (256 KB).
- **DRM:** Kodi's `#KODIPROP:inputstream.adaptive.` lines, before or after a channel's `#EXTINF`:
  `license_type` with `license_key` (`URL|headers|R{SSM}|`, the answer as it comes or `B` for
  base64), `drm_legacy` (`system|URL|headers`) or `drm` (JSON: `server_url`, `req_headers`);
  `stream_headers` and `manifest_headers` give the stream's own User-Agent and Referer.
  Widevine (`com.widevine.alpha`) and PlayReady (`com.microsoft.playready`) with a license
  server play: PlayReady's license the TV's player fetches itself (given the headers), Widevine's
  request the player hands over, posted by the service (`/drm/license`, with the playlist's
  headers) and its answer given back. ClearKey (keys as `kid:key` pairs, JSON or a key server;
  the TV's player has none) plays in the page's own `<video>` through Shaka Player 5.3.3
  (`js/vendor`, Apache 2.0), loaded only for it, without the channel's User-Agent, Referer or
  Cookie (a browser can't send them). A key server's manifest naming only other systems gets
  ClearKey named beside them (else Shaka's error 6012). Another system or template: said so, not
  played. Not repacked by the service.

## Xtream, Stalker and YouTube links

- **Xtream accounts:** checked with `player_api.php` (its `user_info.auth`), then saved as the
  account's `get.php` link (`type=m3u_plus`, `output=ts`: servers' own HLS tends to stall
  minutes in; *Format* switches to `m3u8`). A server without `http(s)://` is `http://`; a
  pasted Xtream link fills in the login.
- **Stalker portals:** read by the service as a MAG box asks (the MAC in a cookie, a MAG
  User-Agent, a `handshake` token) at `portal.php`, else `server/load.php`. Channels
  (`get_all_channels`, else `get_ordered_list` pages, 100 at most within 90 seconds, or with
  *Stalker channels › Whole portal* one after another up to 30,000 channels within 17 minutes, a
  failed page tried five more times over about 4 minutes, a second between pages after that;
  *Channel groups*, `get_genres` listed and only those genres read the same way) become an M3U playlist, genres as groups, and a read that stopped
  short says so;
  a channel's link comes from `create_link` each time it plays, with the MAG User-Agent.
- **A Stalker portal's films and series:** asked as they're shown, never read whole: categories
  (`type=vod` and `type=series`, `get_categories`), a category's titles newest first or a search
  (`get_ordered_list`, up to 42 from a position, 4 of the portal's pages at most), a series'
  seasons and episodes (by `movie_id`; a season that doesn't list its episodes, by `season_id`).
  What's read (a list from a position, a search, a series' seasons) is kept 10 minutes, the last
  40 a portal (*Stalker films and series*: 5, or 0: `&keep=`), so a row shown again isn't asked
  again; ↻ reads it all again. A copy of one of your titles: a search for its name (year
  within one). A source is the service's `/stalker/play`, which asks `create_link` as the player
  opens it and redirects, so a link saved to resume stays good.
- **A channel's own format:** the player's *Format* swaps one channel's `/live/…/123.ts` and
  `.m3u8`, kept by channel (the last 300).
- **YouTube behind a link:** an Xtream channel's link (`…/live/user/pass/id.ext`) is looked at
  first (redirects followed, the answer not read; where it led is kept 5 minutes, or until the
  playlists reload, as a server can renumber its channels); one ending on YouTube plays through
  StremioK's YouTube.
- **The channel browser's preview:** 1.2 s after focus rests on a channel, its first source plays
  in the box (a YouTube channel at 480p), drawn behind the page; moving off it, or anything else
  opening, stops it. One that doesn't start says so, silently, and isn't tried again until focus
  comes back. Not DRM channels.
- **A YouTube channel's page** (`@handle`, `/channel/`, `/c/`, `/user/`, any tab) plays the
  stream that's live on it now: the page as given, its `/live` page, then its Featured tab. Not
  an upload or an ended stream in its place; with none live, it says so.

## Xtream films and series

- **Browsing,** from the TV (`player_api.php`): categories (kept a day) as Discover's genres, a
  category's titles 100 at a time, a title's `get_vod_info` / `get_series_info` for its page;
  it plays `…/movie/user/pass/<id>.<ext>` or `…/series/user/pass/<episode id>.<ext>`.
- **The index,** by the service (`/xtvod/…`): `get_vod_streams` and `get_series` whole, read a
  piece at a time (150 MB, 6 minutes, 100,000 titles each at most) into id, name, year, TMDB
  id and date added; saved in the app's folder a title a line, read and written in small pieces.
  Unused for 30 minutes it leaves memory
  (but for the newest row), and comes back from the file when asked. A list not refreshed for 3
  days is deleted when a guide or list is next asked for; *Clear saved copies* deletes them all.
  Read again after a day (↻ on the
  account: at once, its categories too). It answers the newest row (200), Search and matching.
- **Its playlist:** the `/movie/` and `/series/` lines of an account with films or series (or
  *Live TV only*) are left out of IPTV; the rows are made again once its categories say.
- **Matching** a title from your addons: its TMDB id, else its name and year, both without a
  language tag (`EN - `, `|EN|`), brackets, quality words or accents. An episode: its show,
  then the season and number in `get_series_info`.

## TV guide

- **Where it comes from:** a playlist's typed *Guide link*, else its `url-tvg` / `x-tvg-url`,
  else an Xtream `get.php` link's `xmltv.php` (also in place of a guide the playlist names on its
  own server without the login).
- **Read by the service:** gzipped or not; up to 200 MB, 400 MB unpacked, 5 minutes.
- **Countries:** a `tvg-id`'s `.tr`, a name's ` MX` at the end or `TR:` / `|UK|` / `DE -` at the
  start, else the channel's group's, is its country; it asks in that country and in guides that
  name none. A key without a country two countries' guide channels share answers neither
  (*unclear*).
- **Extra TV guides:** added after `#extra=` (never sent), read after the playlist's own, one
  after another; an extra guide's channel takes only keys the earlier ones left without
  programs. Addons' channels (Home's, favorites) are read in the extra guides alone: by name,
  or an addon's `tvg-id` / `epg_id`.
- **Only your channels:** the app sends their keys (`tvg-id`, else the name, plain) as a bitset
  (two bits a key, up to 1,048,576),
  in a POST's body (a newer TV's service reads 8 KB of a request's address and headers:
  thousands of channels' keys don't fit there).
- **What's kept:** programs from 2 hours ago to 30 hours ahead, 150 a channel (held to that as
  it's read), 120,000 in all (past that, each channel's share shrinks, to 4 at least: what's on,
the one before, the next), each with its picture (`<icon>`). A channel's `<icon>` stands in
  for a missing `tvg-logo` (none into your home network from a guide on the internet).
- **Answers:** kept to 2 MB; the Guide tab asks 20 channels at a time. A channel whose programs
  don't come (no answer, or past the 2 MB) stays on the Guide tab and is asked again 30 seconds
  later.
- **Saved guides:** saved in the service's folder (written whole, then swapped in) and read
  again after 6 hours (a playlist's ↻: its guide at once, `&force=1`).
- **The service's folder** (guides, playlists, Xtream lists): the first a file can be written
  in: the package's data folder, the app's own under `apps_rw` (on a 2024 TV the package's is
  read-only), then one in the system's temporary folder (emptied on a restart), which TizenBrew
  gets too. Its USB token stays in the package's folder. (From ediziks' fork.)
- **How many:** four guides are kept: a fifth's arrival deletes the oldest's file, a file older
  than 2 days is deleted, one over 32 MB isn't read. *Clear saved copies* (Storage) deletes the
  saved guides too.
- **The Guide tab** draws 10 channels at a time, reading their programs (and the next 10's) as
  you come to them. Back from a channel played from it, it moves to the time now, on the channel
  you ended on.

## Live channels

- **CH+ / CH−:** only the latest choice counts: a slower lookup for one you passed doesn't
  replace it, and the spinner and any error are for the channel chosen last. A channel number
  waits a second and a half for a second digit.
- **Choppy sound:** some servers cut a channel's sound (AAC) into pieces that don't start at a
  whole frame. Once a channel plays, StremioK's service looks at the start of one of its HLS
  segments, or of a raw MPEG-TS stream; when its sound is cut that way, the channel restarts
  through the service, which repacks it (see [Live relay](Technical-The-service#live-relay)).
  Remembered per channel link for two weeks; yours (the audio menu) a year. Not for
  encrypted streams or sound it can't read.
  A look still under way stops when you switch channel or close the player, with its downloads
  (zapping doesn't pile them up).
- **Closed captions:** the same look says which caption channels (CC1–CC4) have text, and their
  language (English, Spanish, Portuguese) from its words; none yet: asked next time. On,
  the channel plays through the [relay](Technical-The-service#live-relay), as subtitle tracks. HLS only: a plain
  MPEG-TS stream (Xtream's default) has no playlist to add it to.
- Live addons without a `meta` resource still open, using the catalog entry.
