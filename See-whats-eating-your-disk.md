# See what's eating your disk

A few places this shows up without any extra steps:

- The **status bar** at the bottom always shows free space and inode usage for the filesystem under the active panel.
- Select a directory and open the **Details sidebar** (`i`) — it computes the real recursive size on demand (cancelable, since a huge tree can take a moment), not just the directory entry's own 4K.
- Selecting `/` itself in the Details sidebar shows a **System Info** block instead: every mounted filesystem, its own usage, and load average.
- The **Mounts** screen (`jm`) lists everything currently mounted and whether it'll survive a reboot — useful when "which disk is actually full" isn't obvious from paths alone.

For the classic admin move — "where did 40GB go" — select the directory in question and let the Details sidebar's size computation run; it's the same `du`-style walk, just inside the panel instead of a separate terminal command.

**Full reference:** [The Details sidebar](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#the-details-sidebar), [Status bar](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#status-bar), and [Mounts](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#mounts) in the user guide.
