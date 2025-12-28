Welcome to the **SwitchBru Launcher Wiki**.  
This document serves as the central knowledge base for understanding, using, and extending the SwitchBru Launcher project.

---

## 📖 Overview

**SwitchBru Launcher** is a web-based launcher designed to run on the Nintendo Switch’s hidden browser using **SwitchBru DNS**.  
It provides a console-like home screen for launching games, apps, and websites with controller-friendly navigation.

The launcher prioritizes:
- Compatibility with the Switch browser
- Large, readable UI elements
- Minimal JavaScript overhead
- Emoji-based icons for safety

---

## 🧠 How It Works

1. The Nintendo Switch connects to the internet using **SwitchBru DNS**
2. The captive portal browser opens
3. The launcher is loaded from a hosted URL
4. Navigation is handled using:
   - D-pad / joystick
   - A / B buttons
   - Keyboard fallback

All data (games, apps, web links) is defined in a single JSON file.

---

## 📁 Core Files

### `/index.html`
- Main home screen
- Displays:
  - Games
  - Apps
  - Web
  - Settings
- Contains:
  - Search bar (URL + Google)
  - Hard-coded quick bookmarks
  - Title glow and version text

---

### `/JSON/catalog.json`
Central configuration file.

Structure:
```json
{
  "games": [],
  "apps": [],
  "web": []
}
</code></pre><p>Each entry:</p><pre><code class="language-json">{
  "label": "Display Name",
  "path": "https://example.com",
  "icon": "🎮"
}
</code></pre><p>Notes:</p><ul><li><p>Emoji icons are recommended</p></li><li><p>SVGs and heavy images may fail on Switch</p></li><li><p>External sites should be tested on real hardware</p></li></ul><hr><h3><code>/games/index.html</code></h3><ul><li><p>Loads <code>games</code> from <code>catalog.json</code></p></li><li><p>Features:</p><ul><li><p>Grid layout</p></li><li><p>Search</p></li><li><p>Pin favorites</p></li><li><p>Sort (A–Z, pinned first)</p></li><li><p>Controller navigation</p></li></ul></li></ul><hr><h3><code>/apps/index.html</code></h3><ul><li><p>Loads <code>apps</code> from <code>catalog.json</code></p></li><li><p>Designed for tools and utilities</p></li><li><p>Includes AI apps such as <strong>PerminiGPT</strong></p></li><li><p>Lightweight UI optimized for performance</p></li></ul><hr><h3><code>/web/index.html</code></h3><ul><li><p>Loads <code>web</code> links from <code>catalog.json</code></p></li><li><p>Curated for Switch-compatible sites</p></li><li><p>Useful for dashboards, tools, and info pages</p></li><li><p>Supports pinning, sorting, and search</p></li></ul><hr><h3><code>/settings/index.html</code></h3><p>Customization and preferences page.</p><p>Saved via <code>localStorage</code> (best-effort).</p><hr><h2>🎨 Customization System</h2><h3>Wallpapers</h3><p>Supported options:</p><ul><li><p>Presets:</p><ul><li><p><code>/assets/wallpaper1.jpeg</code> → <code>/assets/wallpaper10.jpeg</code></p></li></ul></li><li><p>Legacy:</p><ul><li><p><code>/assets/wallpaper.jpeg</code></p></li></ul></li><li><p>Custom URL:</p><ul><li><p><code>png</code>, <code>jpg</code>, <code>jpeg</code>, <code>webp</code></p></li></ul></li></ul><p>Features:</p><ul><li><p>Live preview</p></li><li><p>Test image loading</p></li><li><p>Automatic fallback</p></li></ul><hr><h3>Colors</h3><p>Configurable:</p><ul><li><p>Global text color</p></li><li><p>Title color</p></li><li><p>Tile label color</p></li><li><p>Button text color</p></li></ul><p>Applied across:</p><ul><li><p>Home</p></li><li><p>Games</p></li><li><p>Apps</p></li><li><p>Web</p></li></ul><hr><h3>Layout Options</h3><ul><li><p>Tile size:</p><ul><li><p>Small</p></li><li><p>Normal</p></li><li><p>Large</p></li></ul></li><li><p>Title glow toggle</p></li><li><p>Custom version text</p></li></ul><hr><h2>🎮 Controls Reference</h2>
Action | Input
-- | --
Navigate | D-pad / Arrow keys
Select | A / Enter
Back | B / Backspace / Esc
Pin | ⭐ button
Search | On-screen keyboard

<p>Controller support uses <code>navigator.getGamepads()</code> and is best-effort.</p><hr><h2>🌐 Homepage Bookmarks</h2><p>Some bookmarks are <strong>hard-coded</strong> on the Home page for reliability:</p><ul><li><p>Google</p></li><li><p>SwitchBru DNS (legacy dashboard)</p></li><li><p>SwitchBru Games Hub</p></li></ul><p>These load instantly without relying on JSON.</p><hr><h2>⚠️ Nintendo Switch Browser Limitations</h2><p>Important constraints:</p><ul><li><p>WebKit-based captive portal browser</p></li><li><p>No extensions</p></li><li><p>Limited memory</p></li><li><p>Some ES6+ features may fail</p></li><li><p><code>localStorage</code> may clear unexpectedly</p></li><li><p>Heavy JavaScript and video sites may not load</p></li></ul><p>Design decisions reflect these limitations.</p><hr><h2>🧪 Testing Guidelines</h2><p>Recommended:</p><ul><li><p>Test on real Nintendo Switch hardware</p></li><li><p>Use simple layouts</p></li><li><p>Avoid autoplay media</p></li><li><p>Prefer static assets</p></li><li><p>Keep JavaScript minimal</p></li></ul><hr><h2>🧩 Adding New Content</h2><h3>Add a Game</h3><pre><code class="language-json">{
  "label": "New Game",
  "path": "https://example.com/game",
  "icon": "🎮"
}
</code></pre><h3>Add an App</h3><pre><code class="language-json">{
  "label": "My App",
  "path": "https://example.com/app",
  "icon": "🧩"
}
</code></pre><h3>Add a Website</h3><pre><code class="language-json">{
  "label": "Website",
  "path": "https://example.com",
  "icon": "🌐"
}
</code></pre><p>Then reload the launcher.</p><hr><h2>🚀 Future Ideas</h2><ul><li><p>Auto-pinned favorites</p></li><li><p>Homepage widgets</p></li><li><p>Theme presets (OLED / Neon / Dark)</p></li><li><p>Export/import settings</p></li><li><p>Offline fallback pages</p></li><li><p>Animated wallpapers (with static fallback)</p></li></ul><hr><h2>📜 Disclaimer</h2><p>This project is <strong>unofficial</strong> and not affiliated with Nintendo.<br>Nintendo Switch is a trademark of Nintendo.</p><p>This launcher is intended for <strong>educational and personal use only</strong>.</p><pre><code>