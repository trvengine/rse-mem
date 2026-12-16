# rse mem · Community Edition v1.0.0

**Say it once. Your AI keeps it.**

`rse mem` ends AI amnesia and confabulation. It is a **100% local, sovereign, encrypted memory vault** that connects to any Model Context Protocol (MCP) client — Claude Desktop, Cursor, Windsurf, Claude Code, Antigravity, or your own agents.

Not a vector database. Not RAG. Not lossy summaries. Whatever your AI saves or learns comes back **verbatim** — or `rse mem` returns `MISS` when nothing is stored, or `UNAVAILABLE` if the vault was altered on disk.

- **Website & Docs:** [Rse-mem](https://rsemem.trvlabs.com)
- **Built by:** [TRV Labs](https://trvlabs.com) · **Powered by BTGS**

---

## Who It's For

- **Coders & Engineers:** One spec, architecture, and project state shared across Claude Code, Cursor, Antigravity, Windsurf, and your own Linux VPS over SSH — no `CLAUDE.md` drift.
- **Founders, Legal & Finance:** Exact recall for wallets, policies, and decisions — zero silent guessing or paraphrasing.
- **Everyday AI Users:** Set your tone, rules, and preferences once; every connected assistant keeps them verbatim behind Touch ID.

---

## Downloads (`v1.0.0`)

| Platform | Package | Architecture | Download |
| :--- | :--- | :--- | :--- |
| **macOS** | `RSE-Mem-Community-1.0.0-macOS.dmg` | Universal (Apple Silicon & Intel) | [Download DMG](https://github.com/trvengine/rse-mem/releases/latest/download/RSE-Mem-Community-1.0.0-macOS.dmg) |
| **Linux / VPS** | `rse_mem_server-1.0.0-linux-x86_64` | Static ELF (`x86_64`) | [Download x86_64](https://github.com/trvengine/rse-mem/releases/latest/download/rse_mem_server-1.0.0-linux-x86_64) |
| **Linux / VPS** | `rse_mem_server-1.0.0-linux-arm64` | Static ELF (`ARM64`) | [Download ARM64](https://github.com/trvengine/rse-mem/releases/latest/download/rse_mem_server-1.0.0-linux-arm64) |
| **Windows** | Native x64 package | Coming soon | — |

---

## Quick Start

### macOS (Native Desktop App)
1. Open `RSE-Mem-Community-1.0.0-macOS.dmg` and drag **RSE Mem.app** to `/Applications`.
2. Launch **RSE Mem** and click **Connect** next to Claude Desktop, Cursor, Windsurf, Claude Code, or Antigravity, then restart that client.
   *(If macOS shows an unidentified-developer prompt on first launch, open **System Settings → Privacy & Security → Open Anyway**, or install via Terminal below.)*

**1-line Terminal install (no Gatekeeper prompt):**
```bash
d=$(mktemp -d) && \
curl -fL https://github.com/trvengine/rse-mem/releases/latest/download/RSE-Mem-Community-1.0.0-macOS.dmg -o "$d/rsemem.dmg" && \
hdiutil attach "$d/rsemem.dmg" -nobrowse -quiet && \
cp -R "/Volumes/RSE Mem Community 1.0.0/RSE Mem.app" /Applications/ && \
hdiutil detach "/Volumes/RSE Mem Community 1.0.0" -quiet && \
rm -rf "$d" && open -a "RSE Mem"
```

**macOS Vault Privacy:**
- Stored values stay **masked on screen** behind Touch ID or your Mac password on every Reveal and Copy.
- Copied values clear automatically from the clipboard after **30 seconds**.
- Auto-locks when you switch away, and supports **encrypted `.rsemem` Backup & Import** (zero plaintext export).

### Linux / VPS (Zero-Dependency Static Binary)
Works across Ubuntu, Debian, Alpine, Fedora, and minimal containers with zero shared library dependencies:

```bash
mkdir -p ~/.rse_memory/bin
curl -fL https://github.com/trvengine/rse-mem/releases/latest/download/rse_mem_server-1.0.0-linux-x86_64 \
  -o ~/.rse_memory/bin/rse_mem_server
chmod +x ~/.rse_memory/bin/rse_mem_server
```
*(For ARM64 Linux servers, replace `linux-x86_64` with `linux-arm64`.)*

Add to your MCP client config:
```json
{
  "mcpServers": {
    "rse-memory": {
      "command": "/home/YOUR_USER/.rse_memory/bin/rse_mem_server",
      "args": []
    }
  }
}
```

### Share One Vault Across Multiple Computers (SSH)
Drop the Linux static binary on any VPS or home server you control and point every laptop's MCP config to it over standard SSH — encrypted in transit by SSH and encrypted at rest by `rse mem`:

```json
{
  "mcpServers": {
    "rse-memory": {
      "command": "ssh",
      "args": ["-i", "~/.ssh/id_ed25519", "user@YOUR_SERVER_IP", "~/.rse_memory/bin/rse_mem_server"]
    }
  }
}
```

---

## Autonomous Memory & MCP Tools

Once connected, your AI automatically receives autonomous instructions and 5 local MCP tools:

| Tool | Behavior |
| :--- | :--- |
| `memory_remember` | Stores durable facts autonomously as you work under dotted keys (`user.*`, `project.*`, `decision.*`, `agent.instructions`). |
| `memory_recall` | Returns the exact stored value (`HIT`), `MISS` if absent, or `UNAVAILABLE` if the vault was altered on disk. |
| `memory_search` | Finds stored keys by substring or tag. |
| `memory_list` | Lists all stored memory keys. |
| `memory_forget` | Removes a stored entry by key. |

On first use, your AI can store its own persistent operating rules under `agent.instructions` and offer to add a brief autonomous memory rule to your `AGENTS.md`, `CLAUDE.md`, or client user rules so every future session starts grounded in `rse mem`.

---

## Optional Environment Variables

- `RSE_MEM_DB` — Custom path for your encrypted vault file (default: `~/.rse_memory/community_memory.enc`).
- `RSE_MEM_PASSPHRASE` — Custom vault passphrase.
- ~/.rse_memory/trv_witness.log — Local OS-boundary audit log written by rse_mem_server (records file and environment accesses without ever logging stored values or passphrases, so you can verify zero outbound network calls).

> **No password recovery:** Set `RSE_MEM_PASSPHRASE` before storing memories (or on a fresh vault via `RSE_MEM_DB`), and keep the exact same passphrase across all connected clients. If you forget a custom passphrase, neither `rse mem` nor TRV Labs can recover your vault.

---

## Verify Downloads (TRV-Hash)

Verify official release files locally using **[TRV Monolith](https://github.com/trvengine/trv-monolith)** (`trv hash <file>`) against [TRVSUMS.txt](https://github.com/trvengine/rse-mem/releases/latest/download/TRVSUMS.txt):

```text
acbfdf68f73d752348fb398839c87390e481a3bfbd1c8b486c383cc4b795752d  RSE-Mem-Community-1.0.0-macOS.dmg
3f68641adbb560ea94d2a49f594ea81521c6d863649924414d571f71a99d9eb5  rse_mem_server-1.0.0-linux-x86_64
1793577796d0f7829690820103b00ca78eeb9b9ae8a081088abdc0f26d94f121  rse_mem_server-1.0.0-linux-arm64
```

On macOS, you can also verify the app bundle signature:
```bash
codesign --verify --deep --strict "/Applications/RSE Mem.app"
```

---

## Security & Licensing

- **Security & Vulnerability Disclosure:** https://rsemem.trvlabs.com/security.html (`contact@trvlabs.com`)
- **License & Legal Notice:** https://rsemem.trvlabs.com/legal.html
- **Community Edition Window:** Free write access through **2027-02-27 UTC**; afterward writes pause cleanly into Read-Only Mode while Recall, Search, List, Copy, and Encrypted `.rsemem` Backup remain available permanently. To continue writing after the window, install a newer Community Edition release (if available) or obtain a Commercial License (`contact@trvlabs.com`).

Built by **TRV Labs** · Powered by **BTGS** · Patent pending.
