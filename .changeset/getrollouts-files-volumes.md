---
"@computesdk/getrollouts": minor
---

Files go through the sandbox's file API instead of base64 over shell commands, so reads and writes are binary-safe and large files no longer time out. Commands run as `root` by default (new `user` option). Add volumes: `volume.create`, `get`, `list`, `delete`, and `create({ volumes })` mounts them. `sizeClass` `sm`/`md`/`lg`/`xl` now boot the public size templates by default (`sizeTemplates` still overrides them). File calls go through the API origin (`/sandboxes/{id}/files`) and share its HTTP/2 session instead of opening a connection to each sandbox's host, and an idle session now stays open for 5 minutes instead of 1, so a call after a minute of idling no longer pays DNS, TCP and TLS again.
