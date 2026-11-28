# MediaVault UI & Theming Reference

Plugins share the renderer DOM and CSS custom property system with MediaVault so interfaces adapt automatically across light, dark, and custom themes.

---

## 1. CSS Variables & RGB Channels

Theme tokens are applied to `document.documentElement` (`ThemeContext` + `globals.css` + `themes.js`):

- **Surface & Layout Tokens:** `--bg-main`, `--bg-surface`, `--bg-card`, `--bg-card-hover`, `--bg-chrome`, `--bg-chrome-gradient`, `--bg-elevated`, `--shelf-wood`.
- **Typography & Borders:** `--text-main`, `--text-muted`, `--border-subtle`, `--border-focus`.
- **Accents & Status:** `--accent-primary`, `--accent-secondary`, `--accent-glow`, `--accent-danger`, `--accent-success`.
- **Derived RGB Channels:** `--bg-main-rgb`, `--bg-surface-rgb`, `--bg-card-rgb`, `--bg-chrome-rgb`, `--bg-chrome-gradient-rgb`, `--bg-elevated-rgb`, `--shelf-wood-rgb`, `--accent-primary-rgb`, `--accent-secondary-rgb`, `--accent-glow-rgb`, and `--border-subtle-rgb` allow translucent colors such as `rgb(var(--accent-primary-rgb) / 0.15)` or `rgba(var(--accent-primary-rgb), 0.2)`.

---

## 2. Visual Finish Attributes on `:root`

`ThemeContext` sets three boolean string attributes on `document.documentElement`:

- `data-ambient-glow` (`"true"` or `"false"`)
- `data-accent-gradient` (`"true"` or `"false"`)
- `data-surface-depth` (`"true"` or `"false"`)

---

## 3. Icons & Full View Container Behavior

- **Icon Resolution (`icons.js`):** `resolveSectionIcon(iconKey)` matches curated Lucide icons case-insensitively, checks `lucide-react` exports directly, converts kebab-case/snake_case names to `PascalCase`, and falls back to `Folder`. In `PluginContext`, registered actions default to `'Puzzle'` when `icon` is omitted.
- **Full View Host (`PluginFullView.jsx`):** Renders a header bar above a container with `w-full flex-1 flex flex-col min-h-0`. Avoid `position: fixed` full-screen overlays or `100vh` sizing that would overlap the shell chrome or clip scroll containers.
- **Scoped Styles:** Because plugin styles are appended to `document.head` as `<style id="plugin-style-${plugin.id}">` and stay loaded while active, prefix plugin selectors to avoid colliding with core components or other plugins.