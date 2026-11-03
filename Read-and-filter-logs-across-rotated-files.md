# Read and filter logs across rotated files

Stand in the directory holding the logs (`/var/log`, `/var/log/nginx`, a container's own log mount — anywhere) and press **`jL`** (Log Holepunch). Pick the log family — `access.log`, `access.log.1`, `access.log.2.gz`, all collapsed into one entry — and every file in it merges into one chronological stream, decompressed transparently.

From there:

- **Filter** is a real boolean query, not just a substring: `error AND NOT status`, `keyword1 OR (keyword2 AND keyword3)` — with highlighting of what actually matched.
- **Time** takes the same expressions as everywhere else in breakthrough: `last 7 days`, `between 2026-09-01 and 2026-09-30`, `after 14:00`.
- **Level** is a *minimum* severity — `warn` shows warnings and everything worse.
- A mini-timeline above the list shows density over time, colored by whether a bucket contains an error — click or drag across it to set the Time filter instead of typing one.
- `e` / `w` jump straight to the next error / warning.
- `f` toggles follow mode — the same idea as `tail -f`, merged live across every file in the family.
- The current (most recent) file's own lines show first, immediately — older, rotated files stream in afterward in the background (an animated glyph marks it), so opening a big, multi-file family never blocks on reading the whole thing up front. Typing into Filter/Level stays responsive too, even on a multi-million-line family, once everything has loaded.

This works the same way over an SSH connection, reading through that session instead of the local filesystem.

![Log Holepunch with a boolean filter and timeline](https://raw.githubusercontent.com/jagottsicher/breakthrough/develop/docs/images/Bildschirmfoto%20vom%202026-10-25%2014-29-46.png)

**Full reference:** [Log Holepunch screen ("jL")](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#log-holepunch-screen-jl) in the user guide.
