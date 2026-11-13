[Home](Home) › [Technical reference](Home#technical-reference)

# Network folders

- **WebDAV:** listed with `PROPFIND`, one level at a time, always through StremioK's service (no
  CORS rules, and certificates checked as below). Basic or Digest (MD5, `qop=auth`) sign-in.
- **SMB:** 2.0.2 / 2.1 with NTLMv2 or a guest, signed when the server asks (or it's a real
  session); no SMB 1, no SMB 3 encryption. Shares listed through the srvsvc pipe. Home network only.
- **DLNA:** found with SSDP when asked (multicast and broadcast), browsed with ContentDirectory
  `Browse`; folders known by id, their names kept by the service to find a path again. Videos only.
- **Through the service** (Digest, SMB, DLNA): the player gets `/net/<ticket>/f?p=…`, a random
  ticket kept in memory for that folder and sign-in (6 h unused); a share's byte ranges become SMB
  reads, a DLNA file is sent on to its own link (on that server only).
- **The service keeps nothing:** each request names the folder's address in its link and carries
  the sign-in (and a trusted certificate) in headers, never in a link.
- **Certificates:** checked against the bundled list. One no known authority signed is read
  from a handshake with checking off (nothing sent) for the app to ask about; trusted, it's the
  only one the service accepts for that folder (not its name). The TV's player checks its own
  way (the Tizen 6 TV's takes self-made ones).
- **Playing:** the player gets the file's link with the user name and password in it
  (`https://user:password@…`), made as it starts. Sources, Continue Watching and Diagnostics keep
  the link without them.
- **Otherwise as a USB drive** (one index per folder), without downloads or the file hash.
