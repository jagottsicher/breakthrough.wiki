# Ask the AI about what's on screen

Press **`gC`** from almost anywhere in breakthrough — the file panel, Log Holepunch, Git Breach, Firewall, Action Log, Undertow, and more — to open a non-modal chat sidebar. It stays open while you keep navigating underneath it.

Every question already carries a description of whatever's currently on screen: directory contents, a diff, a ruleset, filtered log lines. You ask without ever copy-pasting context by hand.

**Bring your own provider.** Anthropic, OpenAI, DeepSeek, Gemini, a local-or-remote Ollama server, or any other OpenAI-compatible endpoint — including hosted ones like Switzerland's own [Apertus](https://publicai.co) via platform.publicai.co. Model, effort, and API key are all configured per provider, so switching between them never bleeds one provider's settings into another.

**Machiavelli Mode** is the one opt-in step further: off by default, gated behind a warning you have to actually scroll through before it does anything. Turn it on and the AI sees the real thing — actual log lines, the real diff, the full firewall ruleset — not just counts and metadata. How much of that gets forwarded per question is itself a per-provider setting — five named sizes from Tiny to Max, so a small local model behind Ollama can be kept to a much tighter cap than a provider with a large context window.

![AI Consigliere sidebar in Machiavelli Mode, answering a question about log entries in Log Holepunch](https://raw.githubusercontent.com/jagottsicher/breakthrough/develop/docs/images/Bildschirmfoto%20vom%202026-10-30%2019-11-20.png)

**Full reference:** [AI Consigliere](https://github.com/jagottsicher/breakthrough/blob/main/docs/user-guide.md#ai-consigliere) in the user guide.
