[Home](Home) › [Troubleshooting](Home#troubleshooting)

# Where to look

- **Settings › Diagnostics › Logs** lists the last 200 problems since StremioK started (failed
  downloads, playback and script errors, storage full), with secrets masked. Many troubleshooting
  entries say what they note there. *No answer* means none came at all (the connection refused or
  blocked, or a certificate the TV doesn't trust); *Timed out after 20 s*, a server too slow.
- **After a crash** (or the TV closing StremioK), the next launch says so: about when, after how
  long, the memory it used, its last steps and what was logged just before.
- **Slow to start?** *Startup* in Logs shows how long this launch and the one before took to
  apply the stylesheet, draw the first screen, load the addons and show the first title.
- **Diagnostics** also says how StremioK was installed and whether its YouTube service is
  running.
