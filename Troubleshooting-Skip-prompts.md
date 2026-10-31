[Home](Home) › [Troubleshooting](Home#troubleshooting)

# Skip prompts

| What you see | Why, and what to do |
|--------------|---------------------|
| No *Skip Intro* | Skip times may not exist for this episode or release. Check Diagnostics › Logs for lookup failures; if the lookups succeeded but gave no usable times, no prompt is expected. |
| *Skip Credits* in the last 10 seconds only | No service has credits timing for it, so the last 10 seconds count as credits. |
| Anime on a Tizen 3 TV gets fewer skip prompts | A Tizen 3 TV can't reach AniSkip or ARM (they need newer secure connections than its browser makes), so only TheIntroDB, SkipDB and IntroDB are asked. |
