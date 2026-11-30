- [x] I added **one file** at `data/plugins/ximi-chen__dsh-supersede.yml` — that single file is the whole submission. The READMEs are untouched; they are regenerated on `main` after merge.
- [x] My repo's `package.json` declares **`dsh.bundle`** (`dsh.bundle.patch: ./cordis.patch.yml`, next to the `dsh.client` block for the browser half) — not just `dsh.client`.
- [x] My repo is at least **1 day old** — created `2026-11-26T03:47:12Z`.
- [x] `category: ui` — it adds a composer control that changes how a message sent during a running turn is delivered.
- [x] Description states what the plugin does, no superlatives. `description.en` is one line, `description.zh` included; every claim below is checked against the code.
- [x] My repo has the `dsh-plugin` topic.

`dsh-supersede` adds a per-session **Supersede** switch to the left of the composer's tool row. With it on, sending a message while a turn is running cancels that turn and opens the next one with the message; the interrupted turn is labelled “Superseded by a new message”. A message sent while the session is idle starts its own turn exactly as stock.

Two limits, both already stated in the entry's description: the send button still says **Queue**, and the switch only works when **Busy Enter** is set to queue (with Steer it is disabled, and the switch says why).

Pure client bundle: no core package changes, no runtime dependencies, no build step. Tests: `node --test client.core.test.js` (29 tests, Node's built-in runner). `icon` is a GitHub-hosted PNG at `https://raw.githubusercontent.com/ximi-chen/dsh-supersede/main/icon.png`.
