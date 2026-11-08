[Home](Home) › [Troubleshooting](Home#troubleshooting)

# Media servers

| What you see | Why, and what to do |
|--------------|---------------------|
| *No answer* when adding it | A wrong address or port (Jellyfin and Emby: 8096). |
| *Timed out after 20 s* | A slow server: Settings › Content › Media servers › *Wait for a server*. |
| *Quick Connect is off* | Turn it on in Jellyfin (Dashboard › General), or use a password. |
| A new film isn't offered | The server lacks its IMDb or TMDB id, or it's new: *Reload* the server. |
| *No address of … answered* (Plex) | The server is off, or neither on your network nor reachable from the internet (its *Remote Access*). |
| No pictures above the marker | Turn on the library's *trickplay* (Jellyfin), thumbnail extraction (Emby) or *Generate video preview thumbnails* (Plex). |
| Played on the server, not ticked | Marks are read every 30 minutes; one unwatched here since stays so. |
