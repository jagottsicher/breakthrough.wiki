# Work with git without leaving the panel

Press **`jg`** (Git Breach) for the repository behind the active panel's current directory. One dashboard shows staged/unstaged/untracked files, branches, and recent commits together — stage, commit, and diff without ever shelling out.

The diff pane itself toggles between a unified pager and a side-by-side view (`v`) — whichever reads easier for the change in front of you.

Long lines are a toggle too: **`w`** wraps whatever doesn't fit the diff box onto further rows rather than leaving it off the right edge. One setting covers both views, so it doesn't quietly change meaning when you flip with `v`, and staging a hunk with `s` still picks the hunk you're looking at either way. Off by default, remembered between runs.

This is local-only by design: there's no command-execution channel to run git against a remote, so it stays a fast local workflow tool rather than a full git client.

![Git Breach dashboard with status, diff, branches, and commit log](https://raw.githubusercontent.com/jagottsicher/breakthrough/develop/docs/images/Bildschirmfoto%20vom%202026-10-25%2014-24-51.png)

**Full reference:** [Git Breach](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#git-breach) in the user guide.
