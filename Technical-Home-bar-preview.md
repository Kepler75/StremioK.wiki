[Home](Home) › [Technical reference](Home#technical-reference)

# Home bar preview

A small service in the app (`service/preview.js`) gives the TV's Smart Hub its tiles; TizenBrew
has no such service. Only movies and series you can play now get a tile: one you stopped
part-way, or a next episode that has aired (not YouTube, IPTV, sports, radio or USB files). The
tiles are sent when StremioK opens and when you leave it, at most once every 10 minutes (as
Samsung asks); the TV also asks for them now and then. They count as sent only once the preview
service confirms the TV took them; a failure is tried again after 1, 5 and 15 minutes. *Off* empties the row. The 2017 TV shows
no preview for it, so it isn't offered there.
