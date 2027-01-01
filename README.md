# SiloVault — AI Chat Organizer & Exporter (v1.5.0)

Organize, bookmark, folder, and cleanly export your **ChatGPT**, **Claude**, and **Gemini** conversations — **100% locally in your browser** with zero cloud uploads and zero tracking.

## Features
- **Conversation Navigator:** Lists every prompt in long threads with instant search and jump-to-message scrolling.
- **Bookmarks & Local Folders:** Star important answers and group chats across ChatGPT, Claude, and Gemini inside `storage.local`.
- **Clean Multi-Format Export (Free + Pro):**
  - **Free (unchanged):** Unlimited Markdown (`.md`) download & copy, Navigator, Bookmarks, 25 saved chats, 15 prompts, 2 custom folders, 8 languages, Dark/Light theme, `Alt+S`.
  - **Pro (`$4.99` one-time):**
    - **Obsidian Vault (`.zip`):** Single-chat or bulk folder export with YAML frontmatter, tags, `README.md` index, bookmarks highlights, cached local transcripts, and `_Prompts/Prompt-Library.md`.
    - **Optional Local Canvas Image Embed:** Capture already-loaded same-origin/CORS-safe images offline via `<canvas>` (zero external fetches; cross-origin tainted images skipped safely) into Obsidian `assets/` and PDF print view *(Microsoft Word `.doc` omits base64 images to avoid red-X boxes)*.
    - Clean printable **PDF**, **Word (`.doc`)**, **Excel CSV** (including AI table extraction), custom message selection, unlimited folders/chats/prompts, and JSON backup/restore.
- **Hardened Security:**
  - Bundled **DOMPurify 3.5.2** with strict allowlist (`<img>` stays forbidden in untrusted HTML).
  - Zero `innerHTML =` assignments across all extension scripts (strict DOM API rendering).
  - Pure-JS zero-dependency ZIP builder (`src/zip.js`) with path-traversal sanitization and UTF-8 filename support.
  - Strict offline Blob print CSP (`default-src 'none'; style-src 'unsafe-inline'; img-src data:;`).
- **8-Language UI:** English, German, Spanish, French, Italian, Turkish, Russian, and Simplified Chinese (`en`, `de`, `es`, `fr`, `it`, `tr`, `ru`, `zh_CN`).
- **100% Local & Private:** Your chats stay strictly on your device. Only optional Pro license checks contact `api.gumroad.com`.

## Availability
- **Chrome Web Store:** [Install on Chrome](https://chromewebstore.google.com/detail/ibfofibglhdeahipmglcjdapkhdnpcgc)
- **Microsoft Edge Add-ons:** [Install on Edge](https://microsoftedge.microsoft.com/addons/detail/gpjmopdabldbmmmlndleflpmkgggpllk)
- **Firefox Add-ons:** [Install on Firefox](https://addons.mozilla.org/en-US/firefox/addon/silovault/)
- **Opera Add-ons:** In review

## Links
- Website & Guides: https://silotools.github.io/
- Pro License & Support: https://silotools.gumroad.com/l/vsgopo
- Issue Tracker: https://github.com/SiloTools/silovault/issues
- YouTube: https://www.youtube.com/@SiloTools
- Instagram: https://www.instagram.com/silotools/
