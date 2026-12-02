# ColdFusion Ultimate Theme Suite (18 Themes & Icons)

A **100% offline** Visual Studio Code theme suite crafted for **ColdFusion (CFML)**, **CFScript**, **CFQuery (SQL)**, **HTML**, **CSS**, and **JavaScript/TypeScript**. Includes **6 Color Themes**, **6 File Icon Themes**, and **6 Product Icon Themes** — bundled locally with zero external CDNs or web fonts.

---
<img width="1763" height="870" alt="image" src="https://github.com/user-attachments/assets/155e58a4-7374-4cbe-bea2-d86879c1be72" />

## Features at a Glance

- **ColdFusion-First Syntax Highlighting** — Distinct, high-readability colors for:
  - Control & emphasis tags (`<cfset>`, `<cfif>`, `<cfloop>`, `<cfoutput>`, `<cfreturn>`)
  - `<cfscript>` blocks, `component`, `function`, `var`, and CFML scopes (`variables`, `arguments`, `session`, `request`, `form`, `url`)
  - `<cfquery>` & `<cfqueryparam>` with embedded SQL keyword highlighting (`SELECT`, `FROM`, `WHERE`, `JOIN`)
- **6 Distinct Color Themes** — From glowing cyberpunk and playful full-spectrum palettes to corporate glacial and high-contrast accessibility.
- **6 File Icon Themes** — Including Standard Realistic, Neon Outline, Emoji-Fied (`❄️`, `⚙️`, `⚡`, `🚀`), Minimalist Geometric, Gradient Filled, and Retro Pixel Art.
- **6 Fluent & Tech Product Icon Themes** — Custom `16×16` pixel-aligned sidebar icons compiled into local `.woff` icon fonts.
- **Fully Offline** — Every color theme, SVG icon, and `.woff` font is packaged inside the `.vsix`.

---

## Included Themes

### 6 Color Themes
| Theme | Style | UI Type |
| :--- | :--- | :--- |
| **Neon Cyberpunk** | Electric cyans, glowing neon pinks, laser greens, multi-level glowing brackets | `vs-dark` |
| **Rainbow Fiesta** | Full-spectrum vibrant hues, cheerful mint strings, bright italicized comments | `vs-dark` |
| **Deep Space Glow** | Cosmic void canvas with glowing purples, golds, and nebular cyans | `vs-dark` |
| **Tropical Paradise** | Deep ocean teals, sunset oranges, and lush jungle greens | `vs-dark` |
| **Candy Pop** | Saturated pastel pinks, mints, and warm lemon yellows | `vs-dark` |
| **High-Contrast Pro** | Pure black canvas, crisp white text, vivid primary colors for maximum legibility | `hc-black` |

### 6 File Icon Themes
Covers `.cfm`, `.cfml`, `.cfc`, `.cfs`, `.js`, `.html`, `.css`, `.json`, `Application.cfc`, `Application.cfm`, `package.json`, folders (open/closed), and default files:

1. **CF Icons: Standard Realistic** — Clean filled badges with crisp symbols
2. **CF Icons: Neon Outline** — Dark void base with glowing neon borders
3. **CF Icons: Emoji-Fied** — Native emoji file & folder mapping (`❄️`, `⚙️`, `⚡`, `🌐`, `🎨`, `📦`, `🚀`, `📁`, `📂`)
4. **CF Icons: Minimalist Geometric** — Ultra-clean geometric shapes
5. **CF Icons: Gradient Filled** — Smooth SVG linear-gradient badges
6. **CF Icons: Retro Pixel Art** — Crisp `16×16` pixel-art icons

### 6 Product Icon Themes
Custom `16×16` sidebar icons (**Explorer**, **Search**, **Source Control**, **Extensions**, **Settings**, **Debug**):

1. **CF Product: Fluent Design**
2. **CF Product: Material Design**
3. **CF Product: Neon Cyberpunk Glow**
4. **CF Product: High-Contrast Monochrome**
5. **CF Product: Duotone Vibrant**
6. **CF Product: Futuristic Holographic**

---

## Installation

### From VS Code Marketplace
1. Open **Extensions** (`Ctrl+Shift+X` / `Cmd+Shift+X`).
2. Search for **`ColdFusion Ultimate Theme Suite`** (or `avinashshinde.coldfusion-ultimate-theme-suite`).
3. Click **Install**.

### Offline `.vsix` Installation
```powershell
code --install-extension coldfusion-ultimate-theme-suite-3.0.0.vsix
```

---

## Activation

1. **Color Theme:** Press `Ctrl+K Ctrl+T` (`Cmd+K Cmd+T` on macOS) and choose any of the 6 themes (e.g., **Neon Cyberpunk** or **High-Contrast Pro**).
2. **File Icon Theme:** Open Command Palette (`Ctrl+Shift+P`) → **Preferences: File Icon Theme** → pick any **CF Icons: ...** set.
3. **Product Icon Theme:** Open Command Palette (`Ctrl+Shift+P`) → **Preferences: Product Icon Theme** → pick any **CF Product: ...** set.

### Recommended `settings.json`
```json
{
  "workbench.colorTheme": "Neon Cyberpunk",
  "workbench.iconTheme": "cf-icons-gradient-filled",
  "workbench.productIconTheme": "cf-product-fluent",
  "editor.semanticHighlighting.enabled": true,
  "editor.bracketPairColorization.enabled": true
}
```

---

## Building from Source (Local / Offline)

```powershell
npm install
npx vsce package --allow-missing-repository
```

---

## Author & Publisher

Created by **Avinash Shinde** (`avinashshinde`)

- **GitHub:** https://github.com/Shinde-Avinash
- **LinkedIn:** https://www.linkedin.com/in/avinash-shinde-7628b91a5/
- **Marketplace:** https://marketplace.visualstudio.com/publishers/avinashshinde
