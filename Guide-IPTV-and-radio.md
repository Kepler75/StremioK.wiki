[Home](Home) › [User guide](Home#user-guide)

# IPTV and radio

Much of what's here comes from [ediziks' fork](https://github.com/ediziks/StremioK): the channel
list, live TV behind the menus, catch-up, the channel browser, guides by country and the fixes for
big Xtream playlists. Thanks, ediziks!

## Your playlists

Settings › Content › **IPTV** › *Add playlist*, or a configuration file. A playlist is named
after its file (`…/sports.m3u8`: *sports*) or its own name. **An Xtream account** (*Add Xtream
account*): its server, username and password; its
channels are a playlist (*Xtream · server*), with its TV guide. **A Stalker portal** (*Add Stalker
portal*): its address (`http://portal.example.com/c/`) and the MAC address your provider
registered; its channels are a playlist (*Stalker · portal*), a row
per genre. Its own TV guide isn't read: set one with *Guide link*. Each shows its
counts, last download and any error (a failed refresh keeps the saved copy).

- **▲ / ▼** set the order: a channel in two playlists comes from the first, and rows follow
  the order. **↻** downloads one again; all: hold OK on an IPTV channel › *↻ Reload
  playlists* (or the channel browser's last entry).
- OK on one: *Rename*, *Turn off* / *Turn on* (off: its channels hidden, its copy kept), *Edit
  link*, *Guide link*, *Channel groups*, *Remove*.
- **A big playlist:** *Channel groups* keeps the groups you tick (or *▣ From phone*: tick them
  there); StremioK's service reads one
  up to 250 MB. Xtream: *Live TV only* drops its films and series.
- **Tidier lists** (each off until set): *Merge duplicate channels* (one tile: each copy a
  source, the best quality first, or the best played at once and the next if it doesn't start), *Countries first*, *Hide channels with these words* and *Channels with no TV guide* › *Hide* (once the guide is read; favorites stay).
  Copies rank by what the TV measured once played (resolution, frame rate) ahead of their names,
  and stay apart across countries, +1 channels and other-language feeds; backups go last.
  A playlist's divider lines ("-----", "#### UK ####") never show.
- **Auto-refresh** (*Off* by default): every hour, 3, 6 or 12 hours, all playlists and their
  TV guides are downloaded again, as ↻ does, so a channel whose guide came late is back
  on the Guide tab. Never while something plays.

## Films and series from Xtream and Stalker

An Xtream account's films and series come with its channels, as do a Stalker portal's
(experimental):

- **Browse:** a row per account or portal in Movies and Series, newest first (a show is one
  tile, its episodes on its page); Discover lists them by the provider's categories, and Search
  looks through them. The IPTV tab keeps the live channels only.
- **On your own titles:** a film or episode you open from your addons lists the provider's copy
  among its sources (*Xtream*, *Stalker*). Order it, or turn it off, in Source ranking's addons list.
- **Xtream, the first time:** the account's list is read (a minute or two for a big one, then
  once a day): until then its row, Search and copies stay empty. ↻ on
  the account (Settings › Content › IPTV) reads its films and series again at once.
- **Stalker:** titles are read as you browse; a copy is found by searching the portal by name. A portal without a series section may list its shows among the films.
- A copy plays only if the TV plays its file: MKV with DTS sound often doesn't.
- A provider listing no films or series adds nothing; its entries play as it marks them (live:
  no seeking).

## Watching

- **★ Favorites:** hold OK on a channel card, then *Add to favorites*. They're a row of their
  own, first on the IPTV tab (up to 300) and on the Guide tab; hold OK on one › *Move in
  favorites* to order them. **🕘 Recent**, after
  them: the last 25 channels you played.
- **Your addons' channels** work the same way: favorites, the channel list, CH+ / CH−, and
  hidden words. Their programs come from your *Extra TV guides*, matched by name (or `tvg-id`).
- **IPTV** and **Radio** rows, a row per group; a channel's details name its playlist.
- **Films in a playlist:** a file's link (`.mkv`, `.mp4`…, an Xtream `/movie/` or `/series/`
  one), or a DASH or HLS film, can be scrubbed through; Continue Watching doesn't keep it.
- **Sports:** channels marked `tvg-type="sport"` (or `"sports"`, StremioK's own mark) go to the
  **Sports** tab.
- **Guide only:** channels marked `tvg-type="guide"` show on the Guide tab
  alone; OK on a program finds that film in your addons (else Search).
- **A copy that doesn't play right:** no start within 15 seconds, a picture without sound (after
  its first audio track is tried), or sound without a picture: the channel's next copy (an Xtream
  `.ts` link's `.m3u8` too), whatever *The next source* says; the last one's sound repacked.
- **CH+ / CH−** switch through the row a channel came from; the one you stop on starts after a
  short pause; BACK lands on its card.
- **The channel list:** LEFT while a channel plays (or *≡ Channels* on the quick bar). Your
  favorites, then each group; ←/→ the group, ↑/↓ the channel, with what's on now and next. OK
  watches it, and CH+ / CH− then go through that group.
- **A second channel** (Menu › *Second channel*, where the [Multiview test](Settings-Diagnostics#multiview-test)
  played 2 at once): a channel in a small, silent picture over anything you watch; its menu swaps,
  moves or closes it. Over a film, *Watch it full screen* pauses the film (CH+ / CH− change the
  channel, OK or BACK go back). Not DRM, YouTube or one-connection playlists.
- **The channel browser** (Settings › Home › *IPTV tab*): the IPTV tab as groups (addons' TV
  feeds last), a group's channels with what's on now, and the focused one's now and next. In the
  channels, the groups fold to a strip for room; RIGHT on a channel shows the next group. OK watches it, hold OK for its menu. *With preview*: rest on a channel and it plays in the box below, with sound;
  not while one plays behind the menus.
- **Behind the menus** (Settings › Playback › Live TV, off by default): BACK keeps a channel playing
  behind Home. ▶ brings it back full screen, ■ stops it, CH+ / CH− change it; opening anything
  else stops it.
- **A channel's number** (full screen): its playlist's, else its place; OK
  goes now. **0** alone or **PRE-CH**: the last channel.
- Live streams show **● LIVE**: no seeking or resume.
- **DRM channels:** Widevine and PlayReady play if the playlist's license server licenses the TV;
  ClearKey with its keys or key server, through Shaka Player ([only what you're entitled
  to](https://github.com/Kepler75/StremioK/blob/main/README.md#content--legal-note)).
- **YouTube live** channels (`youtube.com`, `youtu.be` links) play too, as does an Xtream channel
  leading there.
- **Choppy sound** on some channels is fixed on its own: the channel restarts ("Fixing this
  channel's sound…"). Or choose for a channel yourself: Red › *Sound: straight from the server*
  or *Sound: repacked by StremioK's service*, kept for that channel (not encrypted ones).
- **Closed captions** in a channel's picture (CC1–CC4): Green lists *Closed captions (CC1)*;
  picking one restarts the channel with them. Ones in your
  default subtitle language turn on by themselves. HLS only: on Xtream, switch *Format* to HLS.

## TV guide

- **Where it comes from:** the guide link a playlist names (`url-tvg`), or an Xtream
  playlist's (`get.php`) own guide. *Guide link* (OK on a playlist) sets another, or puts back
  the automatic one. It's read again every 6 hours, or at once with the playlist's ↻ (its limits: [TV guide](Technical-IPTV#tv-guide)).
- A channel is matched by its `tvg-id`, else by its name, in its country ("TR: FOX" takes the
  Turkish FOX, never the American). A name two countries' channels share takes neither. One
  without a logo in its playlist gets the guide's.
- **Extra TV guides** (Settings › Content › IPTV › TV guide, none until added): epgshare01's free guides by
  country, or any guide's link, read for your addons' channels and those your playlists' guides leave empty.
- ***TV guide names*** › *Also other forms*: for guides that write "Canal Telefé (Argentina)", and
  playlists that tag names ("ENT| Pasiones").
- **Which channel got which:** Settings › Diagnostics › TV guide matches.
- **Catch-up** (a channel whose playlist offers it: an Xtream account's, a Stalker portal's): programs shown
  already, within its days, are marked ↺ on the Guide tab and in a channel's schedule; OK plays one
  as a recording. Hold OK on what's on now: *⏮ From the start*. *When a catch-up recording ends*
  (Settings › Content › IPTV): back where it was picked, or the channel live. An Xtream account's *Catch-up
  time* (OK on it) sets its server's time zone, when its own is wrong.
- **Channel cards** show what's on now and how far along it is; Home's details strip adds its
  description and what's next.
- **While a channel plays,** the bar at the bottom shows Now and Next.
- **Hold OK on a channel card** for its schedule, from 2 hours ago to tomorrow: *▶ Watch now*
  plays it, *★ Add to / Remove from favorites*, and OK on a program shows its description.
- A guide's **program pictures** show in the details strip (a channel's card, the Guide tab).
- **The Guide tab** (once a guide is read): your channels with a guide, a row each, across 2½
  hours from the current half hour, with a line at the time now. ← / → go from program to
  program (the hours move past the edge), ↑ / ↓ to the channel above or below at the same
  time. The details strip describes the focused program; OK on what's on now (or a row still *Loading…*) plays the channel
  (CH+ / CH− then go through the Guide's channels), on a later one shows its description. BACK,
  or a channel that stops, lands on the channel you ended on.
- **Hold OK on a program** in the Guide (or a channel on the IPTV tab): *▶ Watch now*, *★ Add to /
  Remove from favorites*, and *Find in your addons*: a film opens its page with your sources,
  anything else Search.
