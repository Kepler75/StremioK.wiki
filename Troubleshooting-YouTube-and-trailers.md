[Home](Home) › [Troubleshooting](Home#troubleshooting)

# YouTube and trailers

| What you see | Why, and what to do |
|--------------|---------------------|
| "Your phone can't reach the TV just now", and YouTube doesn't play (sideloaded app) | StremioK's service didn't start. Restart the TV fully (hold the power button until it restarts). Another app using port 28099 also stops it: close that app. |
| "… through StremioK's YouTube service, which TizenBrew hasn't started" | TizenBrew didn't start it. Close StremioK and open it again from TizenBrew; if that doesn't help, update TizenBrew. |
| A trailer is skipped for another, with a note | YouTube refuses some studio uploads to the kind of player StremioK uses (they play on YouTube's site). The next trailer plays instead. |
| A YouTube video won't play | Some videos aren't offered in a form the TV's player takes. YouTube's own changes can also need a StremioK update. |
| An addon's YouTube direct links don't play | YouTubio's direct links are made for its server's address, not the TV's. Its *Stremio Player* sources (a video id) play through StremioK's service. |
