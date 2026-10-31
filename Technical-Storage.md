[Home](Home) › [Technical reference](Home#technical-reference)

# Storage

- **Two stores:** the settings storage (about 5 MB, shared by progress, watched marks and
  settings) and the TV's database (IndexedDB) for big copies: Home's saved rows, IPTV playlist
  copies, USB drive indexes, the Trakt history. Saving to the database doesn't hold StremioK up.
- **When the settings storage is full,** what matters wins: saving progress, watched marks,
  settings, addons or playlists clears regenerable caches (saved Home rows, playlist copies, show
  info, saved manifests) until it fits; if it still can't be saved, you're told and it's in
  Diagnostics.
- **When the database is full:** when something large compared with what the TV allows doesn't
  fit, Home's saved rows are given up first, then a USB drive's index, then playlist copies, one
  kind at a time until it fits. A refusal for something small isn't that (the TV refuses even a
  few KB at times, for a while: right after an install, or while its database catches up on
  space it hasn't reclaimed yet): nothing is given up, and it's tried again a minute later, up
  to three times (meanwhile the Trakt history is kept in the settings storage). Each refusal is
  noted in Diagnostics with the item's size, what the TV allows and uses, and its free disk
  space. The Trakt history is only saved again when it changed.
- **TV storage** (Diagnostics › Storage) shows how much the TV says the database uses of what it
  allows, how much of that is StremioK's own data and how much the database's own (old versions
  of items saved again), each item with its size, how many times it was saved since StremioK
  started, and whether it's no longer used or also in the settings storage; then the settings
  storage's largest items and the TV's free disk space. What the TV allows StremioK follows that
  space: roughly a fifteenth of it.
- **Tidying up** deletes the database and writes StremioK's data back into a new one. The 2017
  TV's database doesn't always clear old versions out itself (seen full, with 0.6 MB of
  StremioK's own in 16 MB, refusing every save), so StremioK also does it on its own when they
  take more than half of what the TV allows: half a minute after launch, or when a save is
  refused.
