# SiloVault — Local AI Chat Organizer & Exporter

Organize **ChatGPT**, **Claude**, and **Gemini** conversations into folders, bookmark important prompts, and export full long threads cleanly to **Markdown (.md)**, **HTML**, **CSV/Excel**, or **PDF** — 100% locally inside your browser.

- **Chrome Web Store (Free):** https://chromewebstore.google.com/detail/ibfofibglhdeahipmglcjdapkhdnpcgc
- **Microsoft Edge Add-ons (Free):** https://microsoftedge.microsoft.com/addons/detail/gpjmopdabldbmmmlndleflpmkgggpllk
- **Firefox Add-ons (Free):** https://addons.mozilla.org/en-US/firefox/addon/silovault/
- **Other Browsers:** Opera Add-ons is currently in review
- **Website & Hub:** https://silotools.github.io/
- **Website & FAQ:** https://silovault.netlify.app/
- **Support / Pro:** https://silotools.gumroad.com/l/vsgopo

## Highlights
- Scroll-and-capture extraction for long virtualized conversations on ChatGPT, Claude & Gemini
- Obsidian-ready Markdown export preserving code blocks, language tags, lists, and tables
- Local folders and prompt bookmarks stored only in `chrome.storage.local`
- Zero backend database, zero cloud sync, zero tracking

## How Exports Work Under the Hood
- **Very long threads:** 2-phase local auto-scroll collector (scrolls up first to trigger lazy-loaded history on Gemini/ChatGPT, then sweeps top-to-bottom and deduplicates virtualized turns in chronological order).
- **Code blocks & formatting:** Preserved, not flattened to plain text. PDF exports render `<pre><code>` in dark monospace boxes with line wrapping (`pre-wrap` / `word-break`) alongside tables, lists, headings, and blockquotes (clean monochrome monospace under our strict DOMPurify allowlist). Markdown exports preserve fenced language tags (e.g., ```` ```python ````).
- **Images & strict offline CSP:** `<img>` tags are intentionally stripped by the local-only DOMPurify + CSP print sandbox (`default-src 'none'`) so exports never trigger external network requests, tracking pixels, or break on expired signed URLs.

## SiloTools Studio
- YouTube: [@SiloTools](https://www.youtube.com/@SiloTools)
- Instagram: [@silotools](https://www.instagram.com/silotools/)
