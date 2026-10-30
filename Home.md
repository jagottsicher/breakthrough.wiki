# breakthrough

![breakthrough](https://raw.githubusercontent.com/jagottsicher/breakthrough/develop/docs/images/20260830_000058_01B543A0-5FB0-4374-B58D-31F07F11333F.jpg)

A mouse-and-menu-driven TUI file manager for your POSIX-compliant terminal, built around a real embedded bash shell — written in Go.

This wiki is **not** the full reference. It's a set of short, task-first "how do I actually do that?" answers for the things a sysadmin sits down to do most often. For every keybinding, every setting, and the exhaustive feature list, see the real documentation:

- [README](https://github.com/jagottsicher/breakthrough#readme) — project overview, installing, status
- [User guide](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md) — the complete reference: every screen, every key, every config option
- Built-in help — press `?` inside breakthrough itself, always in sync with the binary you're actually running
- [breakthrough.jens-schendel.com](https://breakthrough.jens-schendel.com/) — the project website
- [jens-schendel.com](https://jens-schendel.com/) — the author's blog

## How do I actually...

- [Find a file fast](Find-a-file-fast)
- [See what's eating your disk](See-whats-eating-your-disk)
- [Read and filter logs across rotated files](Read-and-filter-logs-across-rotated-files)
- [Check what a firewall rule actually does](Check-what-a-firewall-rule-actually-does)
- [Work on a remote box](Work-on-a-remote-box)
- [Recover something you deleted](Recover-something-you-deleted)
- [Rename a pile of files](Rename-a-pile-of-files)
- [Move large amounts of data](Move-large-amounts-of-data)
- [Work with git without leaving the panel](Work-with-git-without-leaving-the-panel)
- [Compare two files or folders](Compare-two-files-or-folders)
- [Ask the AI about what's on screen](Ask-the-AI-about-whats-on-screen)

## Built with

breakthrough is pure Go, no CGO, built on:

- [tcell](https://github.com/gdamore/tcell) — low-level terminal and event handling
- [tview](https://github.com/rivo/tview) — the widget layer: lists, tables, forms, modals

And a handful of focused libraries doing one job each, never reimplemented:

- [pkg/sftp](https://github.com/pkg/sftp) — remote (SFTP) connections
- [creack/pty](https://github.com/creack/pty) — the real pseudo-terminal behind every embedded shell and Terminal tab
- [alecthomas/chroma](https://github.com/alecthomas/chroma) — syntax highlighting in Look
- [klauspost/compress](https://github.com/klauspost/compress) · [ulikunitz/xz](https://github.com/ulikunitz/xz) — fast archive compression/decompression
- [ledongthuc/pdf](https://github.com/ledongthuc/pdf) — PDF text extraction
- [rivo/uniseg](https://github.com/rivo/uniseg) — correct terminal width for emoji and CJK text
- `golang.org/x/crypto`, `golang.org/x/sys`, `golang.org/x/term`, `golang.org/x/image` — the Go team's own extended standard library

See [go.mod](https://github.com/jagottsicher/breakthrough/blob/main/go.mod) for the complete, exact list including every indirect dependency.

---

breakthrough is Apache-2.0, open source, and actively developed. [Contributions welcome](https://github.com/jagottsicher/breakthrough/blob/main/CONTRIBUTING.md) — from a bug report to a new screen.
