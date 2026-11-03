# Work on a remote box

Press **`gc`** (or click the `@` in the header) to open the connection dropdown — pick a saved host, or type `user@host` to connect fresh over SFTP. The panel becomes that remote filesystem: browse, copy, edit, everything works the way it does locally, just over the connection.

A few things worth knowing:

- **Look, Edit, and Open with…** stage a real local temp copy behind the scenes for your usual viewer/editor/pager to use unchanged — Edit only uploads the change back if the file actually changed. Look itself opens right away with a "Downloading…" placeholder instead of waiting for the whole file first.
- Browsing (Enter, "..", Back/Forward, Home, Up, a breadcrumb click) never freezes the panel on a slow link — the current listing stays on screen with a "Loading…" status-bar segment while the new one is fetched in the background.
- Opening a remote host also makes an **embedded Terminal** (`T` / `Alt+T`) available — a real `ssh` session, separate from a one-off shell, backgroundable and switchable like a tab.
- **Sessions** (`js`) lists local `screen`/`tmux`/`Zellij` sessions side by side and can attach to one directly, if that's how you keep work alive across disconnects instead.
- **SSH Keys** (`jk`) inventories your local key pairs and can copy one to a server — backing up the existing `authorized_keys` first, then verifying passwordless login actually works before calling it done.

![SFTP connection list with Details sidebar showing a file's checksums](https://raw.githubusercontent.com/jagottsicher/breakthrough/develop/docs/images/Bildschirmfoto%20vom%202026-10-25%2014-42-19.png)

**Full reference:** [Remote connections (SFTP)](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#remote-connections-sftp), [Sessions](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#sessions), and [SSH Keys](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#ssh-keys) in the user guide.
