# figo-updates

Where Figo boards fetch their updates. Nothing here is run on a computer.

- dev/: test builds for Nur's own boards. Approved by a commit to requests/dev.txt (Nur or the PM).
- stable/: releases. Published only after Nur approves in the stable environment.

Each channel has manifest.txt (which build each board gets; board serials are scrambled)
and manifest.sig (its signature). Boards install only files whose list is signed
with the channel's key and whose SHA-256 matches.
