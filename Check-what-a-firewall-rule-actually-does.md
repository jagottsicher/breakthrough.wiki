# Check what a firewall rule actually does

Press **`jf`** (Firewall). breakthrough reads whichever backend is actually governing traffic on this host — UFW, nftables, or iptables — and shows the real, current rule set, including which rules shadow each other (a common source of "why doesn't this rule do anything" confusion).

Two things that go further than just reading rules:

- **Add a rule** (`a`, UFW/iptables) builds the exact command for a new rule, shows it to you before running it via `sudo`, and automatically reverts it if it looks like it could lock out your own SSH session and nothing confirms it's safe within 30 seconds.
- **Simulate** (`t`, every backend including nftables) answers "if a packet like *this* arrived right now, which rule would actually decide its fate, and why" — without touching the real rule set at all.

That combination — see the real rules, simulate against them, change them with a safety net — is the point: no more guessing from `iptables -L` output or hand-tracing nftables chains.

**Full reference:** [Firewall](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#firewall) in the user guide.
