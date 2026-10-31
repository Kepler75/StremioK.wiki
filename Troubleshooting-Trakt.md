[Home](Home) › [Troubleshooting](Home#troubleshooting)

# Trakt

| What you see | Why, and what to do |
|--------------|---------------------|
| Changes waiting, or not sent | *Trakt sync* (Settings › Content › Integrations) lists each one Trakt refused or that ran out of tries, with what Trakt said. *Sync now* sends everything; *Let them go* drops them. |
| Continue Watching offers an episode you watched on another TV | That TV's watch hasn't reached Trakt yet: check *Trakt sync* (Settings › Content › Integrations) there. Once Trakt has it, the show's next episode shows instead. |
| **Trakt needs reconnecting** | Trakt no longer accepts the sign-in. Nothing is sent (changes wait) until you connect again. |
| A long-running show's episodes don't sync (Trakt says "not found") | Trakt files some shows in two (later seasons as a separate show). StremioK sends the episode again by its TheTVDB number when the addon gives it, so a waiting change goes through once you've opened the show's page. Those episodes' Trakt history isn't shown here as watched. |
| A note that Trakt changes were dropped | At most 200 changes wait; past that the oldest are dropped. Also noted when a change couldn't be saved on the TV (its storage full). |
