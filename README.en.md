# dsh-idol-theme

[中文说明](README.md)

**The multi-idol theme is now maintained in [dsh-cgss-idol-theme](https://github.com/AlyceStocking/dsh-cgss-idol-theme), which includes this project's history.** Use the new package for fresh installs. This repository preserves the public trial. Its Windows companion fails to initialize on DSH versions that no longer provide `agents.roots()`.

## Migrating from the old packages

Existing installations do not switch packages automatically. **Do not enable the old and new themes together.** They share some RPC routes, styles, and companion storage.

1. Wait until sessions are idle. Back up the Windows companion preferences at `$DSH_HOME/idol-desktop/preferences.json` if present. The new package reuses `idol-desktop`. Back up the earlier Yukimi-only package's `yukimi-desktop` directory separately; it does not migrate automatically.
2. In Plugins, disable and remove any installed `dsh-idol-theme` (entry `idol-theme`) or `dsh-yukimi-theme` package.
3. Follow the [migration and installation guide](https://github.com/AlyceStocking/dsh-cgss-idol-theme/blob/main/README.en.md#migrating-from-the-old-packages) to install `dsh-cgss-idol-theme`. The lightweight npm package requires a separate runtime installation for the Windows companion. Enable both the new package and its `cgss-idol-theme` entry, then fully restart the DSH service or the desktop app and its Host.

## Legacy trial notes

The build, installation, and validation notes below describe the old package only. The trial lists 190 Cinderella Girls idols: **188 selectable and 2 pending**. Search by name or romanization. Tapping the doll selects a Chinese line for its current outfit, falling back to the idol's common lines and finally `。。。。。`. See the [roster report](research/roster/README.md) and [trial and expansion notes](research/two-character-trial.md).

## The inherited Yukimi theme

A [Sajo Yukimi](https://wiki.biligame.com/imascg/%E4%BD%90%E5%9F%8E%E9%9B%AA%E7%BE%8E) (佐城雪美) theme for the [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) web UI.

This version adds a Windows companion in a transparent, frameless, always-on-top window. It monitors live root sessions, flips once for each new notice, and displays the selected idol's scene text when available. Tapping the doll shows dialogue without sound. Questions and approvals remain until settled; turn-ending notices are queued and shown once. Clicking a bubble opens its session in Harness. The in-page pet hides only after the companion is ready; the background, signature and card remain available.

Build with `npm install`, `npm run build:client`, `npm run desktop:package`; run `npm run check` and `npm test`, then quit DSH (the script never terminates processes) and run `npm run desktop:install`. Packaging needs Electron 44.5.1; if the GitHub download fails, pass a local zip with `npm run desktop:package -- --electron-zip-dir <directory>`. Installation creates a complete `.tgz` with the Electron runtime, stores an immutable content-addressed archive under `$DSH_HOME/idol-desktop/packages/`, and uses the Desktop application's own CLI to update the profile dependency. Keep this archive: dependency reinstalls can then restore the complete desktop package instead of the old GitHub default branch. Use `npm run desktop:install -- --bundle-only` to build the archive without installing it. Harness program files are not modified.

CLI updates of an existing package preserve its package and internal entry switches; successful installation does not imply enablement. A first-time add writes the package into the profile's `dsh.profile.bundles` and enables it, and the running Host loads it right away (verified on DSH Desktop 0.2.0-rc.2, where the companion started without a restart). If the package had been disabled before, enable it and open its details to check that the internal `idol-theme` entry is enabled too. The package switch preserves individual entry settings, so toggling the package cannot undo a disabled internal entry. Fully quit and relaunch the DSH desktop app and its Host process while sessions are idle. The Host caches modules; closing the main window, toggling the plugin or refreshing the page may retain the previous entry.

`desktop:sync` remains available for temporary development copies and rollback backups. It does not change the profile dependency source, so a package-manager reinstall can overwrite those copies; use `desktop:install` for persistent installation.

Git checkouts do not include the ignored Electron binary; complete distributions must include `desktop/runtime/win32-x64/`. `npm run desktop:preview` runs a synthetic preview without model calls and keeps separate settings in `build/preview-data/`. To restore a backup, disable the plugin and run `npm run desktop:sync -- --restore-backup <backup-directory>`, then fully quit and relaunch DSH to load the restored Host modules.

Pet position, outfits, the detached settings panel position and notification acknowledgements live under `$DSH_HOME/idol-desktop`. The Host uses a local Windows named pipe with a random handshake to talk to its owned helper and authenticated DSH Connection RPC to reach the page; no extra network port is opened. Minimizing or hiding Harness keeps the pet visible; disabling the plugin or quitting Harness closes it. A normal turn ending is not proof that an entire project is complete.

Dragging reaches each display's edges and corners using the pet's own bounds, independently of its transparent carrier window. Bubbles and settings open on the side with available space. Saved positions refer to the pet itself; previous window-based positions migrate automatically.

Only the current outfit and the next one preload (up to eight sprites); the detached settings window preloads nothing and loads just the sprite you pick. Switching waits for image decoding and keeps the previous sprite while loading or on failure, avoiding a blank first outfit change.

Session notices raise the companion and its bubble above other windows without taking keyboard focus. The elevated layer is maintained while a notice remains visible, then returns to the normal floating layer.

Historical messages and code blocks use translucent reading surfaces. The opaque composer card masks scrolled messages and shows a soft blue-violet focus glow, while keeping the host's dock gradient, dynamic sizing and upward menus.

Restyles the page — colors, background, sidebar, and a few interactive widgets — around Yukimi Sajo from *THE iDOLM@STER Cinderella Girls*.

## Features

- **Visible background art** with translucent reading surfaces limited to messages and tool content; supports light and dark palettes.
- **Always-visible floating doll**: in the Web page it is never folded into a sidebar or dialog (the Windows companion replaces it once ready); drag, click to flip with dialogue, double-click to change outfits, and long-press to choose a doll or background.
- **Keyboard interaction**: Enter/Space interacts, the context-menu key opens settings, and Escape closes settings.
- **Floating card and signature**: the card remains draggable, automatically cycles, and advances on click.
- **Responsive extras**: below 1100px wide or 640px tall, only the Mobamas card and signature hide. The doll scales down but stays mounted and visible. Extras return with their previous display preferences when space permits.
- **Full conversation width**: no decoration sidebar, reserved column or decoration gallery dialog.
- **Viewport bounds**: doll dragging/resizing and the settings panel stay within the viewport.

The threshold is defined by matching client/CSS media queries. In the Web profile, preferences are page-local and reset on reload. The Windows companion saves preferences locally and synchronizes them with the desktop app's page.

## Legacy Web installation (for reference only)

Install with dsh's own plugin management command (the package then appears in the Settings → Plugins management UI):

```bash
dsh plugin --profile web add github:AlyceStocking/dsh-idol-theme
```

Stop any running Web server, then start it again:

```bash
dsh web
```

or `dsh --profile web`.

> Do not install by copying into `node_modules` and editing `cordis.patch.yml` by hand: the plugin runs, but because it is not a pnpm dependency of the profile, the plugin management UI will not list it and it cannot be toggled or removed from the UI.
> `DSH_HOME` defaults to `C:\Users\<you>\.dsh` on Windows.

## Development and validation

For Web profile style iteration, edit `lib/client.js` directly. Shared artwork URLs and the fallback line live in `lib/assets.js`; run `npm run build:client` after editing them to regenerate the client asset block.

`npm run audit:dialogue` collects common lines and `npm run audit:serifu` collects outfit-specific lines from BWiki. Run `npm run build:characters` and `npm run build:client` to embed the collected text, then `npm run check` and `npm test`.

The installed Web profile uses a file copy. For browser-only style or artwork changes, sync the generated `lib/client.js` to that profile's plugin directory and refresh the browser page. Stop and restart `dsh web` if the previous client remains cached.

For the Windows companion, follow the complete build, package and sync workflow above, then fully quit and relaunch the desktop app and its Host process. Copying only `lib/client.js` does not update the Host bridge or the companion executable. See the [validation record](docs/validation.md) for Web and Windows companion results, their tested scope, and official references.

## License & credits

- **Code**: [MIT License](LICENSE), © 2026 AlyceStocking.
- **Images**: Bandai Namco Entertainment, Cygames, and other rights holders retain the rights to the characters and artwork. The plugin loads images from [BWiki imascg](https://wiki.biligame.com/imascg) URLs and does not bundle official image files.
- **Dialogue and metadata**: The plugin embeds and distributes collected Chinese dialogue translations and asset metadata. The code's MIT license does not cover third-party content. Check the source site's terms, attribution requirements, and permissions before redistributing it.
- Personal / fan use only; not for commercial use.

## Thanks

- Character & assets: [imascg wiki](https://wiki.biligame.com/imascg/佐城雪美)
- Palette based on Yukimi's image color `#171C8F` noted on the wiki page.
