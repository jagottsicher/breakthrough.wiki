# Find a file fast

Press **`f`** on either panel. A side panel opens next to the file list with:

- A **Glob filter** — type part of a name, breakthrough narrows the list live. No wildcards needed for a simple substring; add `*`/`?` for real glob patterns.
- A **Size filter** — `> 1m and < 1g`, in plain English.
- A **Modified time filter** — `last 7 days`, or an explicit range.
- **Labels** — narrow to only your color-labeled files.
- **Exclude dirs** — keep `node_modules`, `.git`, and the like out of the results.

All of these combine — you're not choosing one filter, you're stacking them.

For a real recursive search across a whole subtree (not just the current directory), that's a separate screen: `Search` finds files by name, content, or both, using `locate`/`find`/`grep` under the hood — whichever's actually installed, with a graceful fallback.

![Filter panel open on a directory listing](https://raw.githubusercontent.com/jagottsicher/breakthrough/develop/docs/images/Bildschirmfoto%20vom%202026-10-25%2014-20-07.png)

**Full reference:** [Filtering](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#filtering) and [Search](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#search) in the user guide.
