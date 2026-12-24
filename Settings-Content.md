[Home](Home) › [Settings reference](Home#settings-reference)

# Content

## Addons

Adding, ordering and managing addons: the user guide's
[Getting started](Guide-Getting-started#add-your-addons). Each shows its logo, or else its initial.

| Setting | Choices | What it does |
|---------|---------|--------------|
| *+ Add addon* | a manifest link | Adds an addon (`https://…/manifest.json`, or a `stremio://` install link). Only v3 addons work. |
| *Import addons from your Stremio account* | | Lists your Stremio account's addons to tick and import. |
| *Import addons from Nuvio* | | The same for a Nuvio profile's addons (badged N). |
| *AIOManager* | | Its own page: see [AIOManager](#aiomanager). |
| Each addon | ⇈ ▲ ▼ ⇊ ↻; OK: *Turn off* / *Turn on*, *Remove*, *Share*, *Configure* | ↻ reloads it. *Share*: its link's QR code (with your tokens: your devices only). Higher addons describe titles first. |
| *Wait for addons* | **Normal** (12 s; sources 15, search 25), 20, 30, 45, 60 seconds | Longer helps an addon that sleeps when unused. |
| *Local-network links from internet addons* | **Blocked**, Allowed | Blocked: internet addons can't link into your home network; yours still can ([Privacy](Privacy#your-home-network)). |

## AIOManager

Settings › Content › Addons › *AIOManager* (the sideloaded app or TizenBrew).

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Address* | ElfHosted, Midnight's, Yeb's, Kuu's, *Another address…* | Your AIOManager instance. |
| *API key* | your account's | Shown as `••••1234`. A key AIOManager refuses is forgotten and asked for again. |
| *↻ Sync with AIOManager* | | Lists what it would refresh, add or remove, none ticked; *Apply N* does the ticked ones. |
| *Forget AIOManager* | | Clears the address, the key and the record of what came from it. Your addons stay. |

## Streaming server

A Stremio streaming server or a TorrServer on your network (a computer or a NAS) plays the
sources that are only torrents; Stremio's can also convert a video the TV can't play.

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Server* | **Off**, Stremio server, TorrServer | The one you run. Stremio's comes with its app for computers (port 11470) or alone; TorrServer's usual port is 8090. |
| *Address* | its link, e.g. `http://192.168.0.10:11470` | *Test* says whether it answers. |
| *Wait for a torrent to start* | 45 seconds, 1, **2**, 3, 5 minutes | How long a torrent source gets to start (finding people sharing it) before the next. |
| *Convert videos the TV can't play* | **Off**, On | Stremio's server only: a source that doesn't start is tried once more, converted. The 2017 TV can't play what it converts. |

## Download client

Your qBittorrent or Transmission (on a computer or a NAS). Hold OK on a torrent source and pick
*Send to …*: the whole torrent (a season pack: every episode) goes to it, and it downloads to its
own folders. Not in a Kids profile.

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Client* | **Off**, qBittorrent, Transmission | qBittorrent's Web UI (usual port 8080), Transmission's web interface (9091). |
| *Address*, *User name*, *Password* | its link, e.g. `http://192.168.0.10:8080`; its web sign-in | Kept on the TV. *Test* signs in and shows its version. |
| *Category* / *Download folder* | qBittorrent: a category; Transmission: a folder on its computer | Empty: none, or the client's own folder. |

## Integrations

| Setting | Choices | What it does |
|---------|---------|--------------|
| *TMDB* | an API key | Episode stills and ratings, *Cast & more*, collections, "More like this", where to watch, episode trailers, Browse and People in Discover, the People row in Search. |
| *OMDb* | an API key | IMDb episode ratings (the ★ Episode ratings grid). |
| *MDBList* | an API key | The ratings line on title pages (IMDb, Rotten Tomatoes, audience score, Metacritic, Letterboxd). |
| *Where to watch: country* | **automatic** (the TV's language region; US when it has none), or a country | The country for TMDB's where-to-watch services and Discover's Browse catalogs. |
| *Details language* | **automatic** (StremioK's language; English: the addons' own), *As the addons give them*, or a language | With a TMDB key: names, synopses and genres (episodes' too) from TMDB in this language, where it has them. A language without a country: the *Where to watch* country's version, when TMDB has one. |
| *Trakt account* | connect / disconnect | See [Trakt](Guide-Trakt). |
| *Trakt sync* | *Sync now*, *Let them go* | When it last synced, changes waiting, and any Trakt refused with what it said. |
| *Nuvio account* | connect; *Sync now*, *Disconnect* | Kept in step with a Nuvio profile: progress, watched marks, Library. |
| *Stremio account* | connect; *Sync now*, *Disconnect* | See [Your Stremio account](Guide-Your-Stremio-account). |
| *Home Assistant (MQTT)* | **off** / on; the broker, a user and password, the TV's name | What's playing, shown in Home Assistant. See [Home Assistant](Home-Assistant). |
| *Accept commands* | **off** / on | Home Assistant's buttons, audio and subtitle choices, and *Open* work StremioK. |
| *Play links* | **off** / on | *Open* plays web addresses too (privately). Shown with *Accept commands* on. |

## IPTV

Your M3U playlists: *Add playlist*, *Add Xtream account* (server, username, password; OK on
it for *Format*: **MPEG-TS** or HLS), *Add Stalker portal* (its address and MAC address), ▲ / ▼ to order
them, ↻ to download one again, and OK on one for *Rename*, *Turn off* /
*Turn on*, *Edit link*, *Guide link* (empty: its own), *Channel groups*, *Remove*; Xtream:
*Live TV only*, *Catch-up time*, *One stream at a time*, *Guide time*. Each says whether its guide was read. See [IPTV and radio](Guide-IPTV-and-radio).

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Auto-refresh* | **Off**, Every hour, Every 3 hours, Every 6 hours, Every 12 hours | Everything read again, as ↻ does. |
| *Largest playlist on the TV* | **20 MB**, 40, 60, 100 MB | What the TV holds: 1,500 channels per MB; above 20 MB an older TV may run short. The service reads up to 250 MB, sending what fits (*Channel groups*: only those). |
| *Stalker channels* | **First 100 pages**, Whole portal | How much of a portal is read (100 pages: about 1,400). *Whole portal*: minutes each ↻; a portal may block such a MAC. *Channel groups*: only those. |
| *Stalker films and series* | **Kept 10 minutes**, Kept 5 minutes, Off | How long a portal's row, category or search is kept. |
| *Channel list ›* *Merge duplicate channels* | **Off**, On: each copy a source, On: the best copy at once | One tile per channel listed twice or more: copies as sources, best first, or the best at once (the next if it fails). |
| *Channel list ›* *Sort channels* | **As the playlist has them**, A–Z, in each group | How a group's channels are shown; their numbers stay the playlist's. |
| *Channel list ›* *Countries first* | **None**, your list | These countries' (UK, US…) or first words' (VIP) groups first. |
| *Channel list ›* *Hide channels with these words* | **None**, your list | Left out when its name or group has one (your addons' channels too); adult words suggested. |
| *TV guide ›* *Extra TV guides* | **None**, epgshare01's by country, a link | Up to 6, for your addons' channels and those your playlists' guides leave empty. |
| *TV guide ›* *TV guide names* | **As written**, Also other forms | Other forms: "Canal Telefé (Argentina)" is Telefe; a tag like "ENT\|" is left out. |

## YouTube

| Setting | Choices | What it does |
|---------|---------|--------------|
| *YouTube account* | Sign in, Sign out | A code entered on your phone; each profile signs in for itself. |
| *Subscriptions* | **On**, Off | Signed in: your channels' newest videos, a Home feed and Discover catalog. |
| *+ Add my channels and lists* | | Signed in: each subscribed channel and each of your lists (private ones read signed in) as a catalog. |
| *YouTube in Search* | **On**, Off | Adds YouTube · Videos, Channels and Live now rows to Search. |
| *YouTube in Continue watching* | **On**, Off | Off: YouTube videos stay out of it; each still resumes. |
| *+ Add catalog* | a channel, playlist or search | Up to 40 catalogs, shown as Home feeds and Discover catalogs. A source containing `{term}` becomes a search-only catalog. |
| Each catalog | *Rename*, *Source*, *Search type* (**Auto**, Videos, Channels, Live now), *Sort order* (**Relevance**, Upload date, Views, Rating; for searches), *Type* (**YouTube**, or your own, like "Podcasts"), *Turn off*, *Remove*, ▲ / ▼ | Live now with a channel: what it's streaming. |
| *+ Copy from YouTubio* | | With a YouTubio addon installed: its catalogs become yours. |
| *Video titles* | **Original**, English | Titles in the language they were uploaded in, or as YouTube translates them. |
| *SponsorBlock* | **On**, Off | Sections other viewers marked, on every YouTube video except trailers. |
| *SponsorBlock sections* | Skip, Ask, Show on the bar, Off, for each kind | By default sponsors are **skipped**, self-promotion and interaction reminders **asked**, intros, endcards, previews, filler and non-music **shown**. |
| *DeArrow titles* / *DeArrow thumbnails* | **On**, Off | Titles and thumbnails other viewers rewrote, on StremioK's own YouTube cards and pages. |

## Streaming apps

The apps a title's "where to watch" sources open. Most are found by name; list the one to use
where the TV has several for a service. Your apps first (OK removes one), then this TV's apps
to add (OK adds one; hidden system apps on request). On the TV only.

## USB drive

| Setting | Choices | What it does |
|---------|---------|--------------|
| Each drive | *Index again* | Its index: videos, how many are matched, when. |
| *Match videos to titles* | **Off (not asked yet)**, On, Off | File names looked up with your search addons; asked the first time a folder has videos. |
| *Show hidden files* | **Off**, On | Lists files starting with "." and the system folders. |
| *Clear the USB index* | | Title pages stop offering the drive's files; Local still browses it. |
| *Forget matches* | | Every video is matched again from its name, yours too. |

## Network folders

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Add a network folder* | WebDAV, SMB share, DLNA server | Its address and sign-in, a share to pick, or a server found (see the [user guide](Guide-A-network-folder)). |
| Each folder | *Turn off* / *on*, *Index again*, *Edit address and sign-in*, *Rename*, *Remove* | Off: its sources set aside, its index kept. |

## Media servers

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Add a Jellyfin or Emby server* | | Its address, then a user name and password, or Jellyfin's Quick Connect (see the [user guide](Guide-Your-media-server)). |
| *Add a Plex server* | | A code to enter at plex.tv/link, then which of your account's servers. |
| Each server | *Turn off* / *on*, *Reload*, *Sign out and remove* | See the [user guide](Guide-A-network-folder#what-you-get). |
| *Wait for a server* | **Normal** (20 s), 45, 90, 180 seconds | Longer for a slow one (a Raspberry Pi). |

## Nuvio plugins

Only on 2017 and newer TVs, with the sideloaded app (2018–2020 ones: experimental). What they are and the risks: [Nuvio plugins](Nuvio-plugins).

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Nuvio plugins* | **Off**, On | On (after a warning): your plugins look for sources on title pages. |
| *+ Add a repository* | its address | Downloads its list of plugins and their code. |
| Each repository | *↻ Refresh*, *Remove*, each plugin On / **Off** | Gets its latest plugins, removes it, or turns one on or off. |

## Import configuration file

A link to a text file (up to 1.5 MB) with one addon link, playlist link or API key per line;
`#` lines are ignored. From your phone: its link, or the file (chosen or pasted); or a backup
on a USB drive. What it has is listed to tick and import. See [Getting started](Guide-Getting-started#add-your-addons).

## Export configuration

Addons (in order), playlists, portals, API keys, settings, network folders, media servers,
download client, Nuvio plugins and, if ticked, history (progress, watched marks, favorites),
for your phone or a USB drive (`StremioK/stremiok-backup.txt`). It holds passwords: keep it private. Imports replace yours.
