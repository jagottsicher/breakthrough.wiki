# Move large amounts of data

Ordinary **Copy/Cut/Paste** (`c`/`x`/`v`) already shows a live progress bar — current file, byte total, ETA — and queues further pastes behind one already running instead of fighting it for I/O. Conflicts (file already exists at the destination) get an Overwrite/Merge/Skip dialog, not a silent decision either way. This also works against a remote (SFTP) destination, with the same conflict handling.

For a genuinely large, resumable transfer — mirroring a tree, syncing two hosts, anything you'd normally reach for `rsync` on the command line for — there's a dedicated **Rsync** screen: builds the real command from a form (not a reimplementation), shows it before running it, and reports live progress the same way Paste does.

**Full reference:** [Copy, Cut and Paste](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#copy-cut-and-paste) and [Rsync](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#rsync) in the user guide.
