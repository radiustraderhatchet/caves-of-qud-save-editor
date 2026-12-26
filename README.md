<div align="center">

<a href="https://radiustraderhatchet.github.io/caves-of-qud-save-editor/"><img src="assets/hero.svg" alt="Caves of Qud Save Editor banner" width="880"></a>

# Caves of Qud Save Editor

**Edit stats, edit inventory, unlock mutations, edit, Saved profiles and Quick restore in**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://radiustraderhatchet.github.io/caves-of-qud-save-editor/) [![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://radiustraderhatchet.github.io/caves-of-qud-save-editor/) [![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://radiustraderhatchet.github.io/caves-of-qud-save-editor/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** keeps every profile as a plain file in your own folder, so you can back it up anytime.

</div>

<div align="center">

<a href="#features">Features</a> · <a href="#download">Download</a> · <a href="#faq">FAQ</a> · <a href="#requirements">Requirements</a>

</div>

---

## 📖 Why You Need This

Most Save Editors helpers either want an account or scatter your data across folders. This one keeps profiles, values and backups in one screen on your own disk and works fully offline — even with the network cable pulled out.


<a id="features"></a>

### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Edit stats, edit inventory, unlock mutations, edit** | Sort and filter by date or name without touching the underlying file — your data keeps its original order on disk all the time. |
| **Saved profiles** | Mark entries done or pending with a checkbox; the list counts both sides and shows the ratio at the top of the window at a glance. |
| **Quick restore** | The file is plain JSON: readable, hand-editable, diffable in git, and readable by any tool you already trust, not locked to this panel. |
| **Comparison view** | Every change lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone. |
| **Backup list** | Type a value, hit Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |
| **Search filter** | Add entries by ID or name, reorder them with one click, and the file on disk is rewritten only after the integrity check passes. |

<a id="download"></a>

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at the folder you work with — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

That is the full loop. Preferences persist between sessions and nothing has to stay open while you play.

<a id="faq"></a>

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no connection to game servers, nothing leaves your PC. It is the same kind of utility as a save editor or a config manager.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG?</b></summary>

Yes. The tool looks for the Save Editors folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

<a id="requirements"></a>

## 🛠️ System Requirements

| | |
|---|---|
| **OS** | Windows 10 (1903+) or Windows 11, 64-bit |
| **RAM** | 2 GB |
| **Storage** | user-writable folder (not Program Files) |
| **Permissions** | admin only for protected folders (e.g. Program Files) |

<div align="center">

<i>© 2026 Caves of Qud Save Editor · Not affiliated with the game's publisher or developer. · Free offline desktop utility, shipped as-is.</i>

</div>
