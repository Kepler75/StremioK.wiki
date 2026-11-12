[Home](Home) › [Troubleshooting](Home#troubleshooting)

# Nuvio plugins

See also [Nuvio plugins](Nuvio-plugins); only a plugin's author can fix it.

| What you see | Why, and what to do |
|--------------|---------------------|
| No *Nuvio plugins* in Settings › Content | Plugins need a 2017 or newer TV and the sideloaded app (not TizenBrew). |
| *Couldn’t add it: not valid JSON*, *HTTP 404*, or *not a plugin repository* | Not a repository's `manifest.json`. Directory sites hide it behind *Copy*; some list repositories that are gone. |
| A title shows no plugin sources | *Nuvio plugins: On*, the plugin ticked (✓, not ○), and a TMDB key (Settings › Content › Integrations): most plugins find nothing without it (Logs: *No TMDB number*). |
| Still none | Logs name each plugin that failed and why. Its site may have changed or block your region. |
| The source list keeps loading | It waits for every plugin that's on, up to 20 s each (30 s, one at a time, on 2017–2020 TVs). Keep only a few on. |
| A plugin's source doesn't play | Many are MKV files, often HEVC, which 2017–2020 TVs can't play. Or hold OK › *Play through StremioK's service*. |
| A request refused: *a link into your home network* | Settings › Content › Addons › *Local-network links from internet addons* is Blocked. |

Plugins with their own settings run on their defaults. One its repository marks off is still
listed, off like the rest.
