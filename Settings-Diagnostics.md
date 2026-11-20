[Home](Home) › [Settings reference](Home#settings-reference)

# Diagnostics

The Diagnostics page also says how StremioK was installed (sideloaded `.wgt` or TizenBrew) and
whether its YouTube service is running. Nothing in Diagnostics leaves the TV.

## Logs

The last 200 problems since StremioK started (failed downloads, playback and script errors,
storage full), newest first, with keys, tokens and passwords masked; *Clear log*; *Send to
your phone* (a text file of the logs and *Startup*, oldest first, with StremioK's version, how
it's installed and the TV's model and Tizen version, to attach to a report). When
StremioK closed without being exited (a crash, or the TV closing it), the next launch says so,
with its last steps. *Startup* shows how long this launch and the one before took. See
[Troubleshooting](Troubleshooting-Where-to-look).

## Storage

| Setting | Choices | What it does |
|---------|---------|--------------|
| *Use the TV's database* | **On**, Off | The database holds StremioK's big copies (Home's saved rows, playlists, USB indexes, watched histories). Off: in the settings storage (about 5 MB), the database deleted. |
| *TV storage* | | What StremioK keeps, item by item, with sizes (its saved TV guides too), and the TV's free disk space. |
| *Tidy up the TV's database* | | Gives back the space of old versions the TV hasn't cleared out. |
| *Clear saved copies* | | Gives up the copies that can be made again (Home's saved rows, IPTV playlist copies, saved TV guides and Xtream lists, the USB index). |

## Installed apps

The TV's apps with their IDs (hidden system apps on request). OK on one opens it: a check of
which apps StremioK may launch from this install. On the TV only.

## TV guide matches

Once a TV guide is read: how many IPTV channels got a guide channel (with a program on now, or
nothing on), and which got none and why: *unclear* (two countries' channels share its name), *not
in its guide*, *no guide read*. *⇧ Send to your phone*: every channel and what it got, as a file.
