# HA File Editor Pro

[![Version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FThoky81%2Fha-file-editor-pro%2Fmain%2Ffile_editor_pro%2Fconfig.yaml&query=%24.version&label=version&color=blue)](file_editor_pro/CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![Architectures](https://img.shields.io/badge/arch-amd64%20%7C%20aarch64%20%7C%20armv7%20%7C%20armhf%20%7C%20i386-lightgrey)
[![Buy me a beer](https://img.shields.io/badge/Buy%20me%20a%20beer-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/T6Y62BTXSZ)

A modern, multi-tab editor for your Home Assistant configuration, running as a Home Assistant **app** (add-on) in the sidebar. It feels like a light VS Code, but knows Home Assistant: it completes your entity IDs and services, checks YAML and Jinja as you type, previews templates, checks the config, reloads and restarts, and commits to git.

[![Add this repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FThoky81%2Fha-file-editor-pro)

![Main view in the GitHub Light theme](docs/screenshots/01-main-light.png)

## Features
- **Editing:** multi-tab with preview tabs, split view, YAML / Python / JSON highlighting, fold gutters, indent guides or indent rainbow, rainbow brackets, minimap, find and replace with regex, toggle comment, select all on touch devices.
- **Home Assistant aware:** autocomplete for entity IDs and services, live YAML validation, a Jinja checker with fix hints, and a Jinja template preview rendered by your Home Assistant.
- **Home Assistant actions:** check config, restart, and reload automations, scripts, scenes, templates, groups or helpers from the status bar.
- **Git:** real git on `/config`: change list with M / A / U / D badges, selective staging, commit, pull, push, a history browser with restore, and *Stop tracking* for folders such as HACS integrations. Secrets are in the default `.gitignore`.
- **Files:** a file tree with upload, download, rename, duplicate and delete; cross-file search; folders you never browse (icon packs) can be hidden from the tree to keep it fast.
- **Command palette** (`Ctrl+Shift+P`) with every command, YAML snippets and quick file open.
- **8 themes** (5 light, 3 dark) plus a theme editor, and a built-in terminal.

The full list with shortcuts is in the [documentation](file_editor_pro/DOCS.md); every change is in the [changelog](file_editor_pro/CHANGELOG.md).

## Install
1. Click the **Add repository** button above, or add it by hand: in Home Assistant open the app store (**Settings → Apps**, called **Add-ons** before 2026.2), then **⋮ → Repositories**, and add `https://github.com/Thoky81/ha-file-editor-pro`.
2. Install **File Editor Pro** from the store and start it.
3. Open it from the sidebar (*File Editor Pro*). It runs through Ingress, so it is only reachable inside Home Assistant.

Optional: set a git name and email on the app's **Configuration** tab for your commits.

## Screenshots
| | |
|---|---|
| ![HA Dark theme](docs/screenshots/02-main-dark.png) HA Dark theme | ![Cream theme](docs/screenshots/03-main-cream.png) Cream theme |
| ![Command palette with YAML snippets](docs/screenshots/04-cmdpal.png) Command palette with YAML snippets | ![Settings](docs/screenshots/05-settings.png) Settings |
| ![Editor actions menu](docs/screenshots/06-fab-menu.png) Editor actions menu (handy on tablets) | ![Jinja template preview](docs/screenshots/07-jinja.png) Jinja template preview |
| ![File context menu](docs/screenshots/08-context-menu.png) File context menu | ![Indent rainbow](docs/screenshots/00-rainbow.png) Indent rainbow |

## What the app can access
| | Access | Why |
|---|---|---|
| `/config` | read and write | your Home Assistant configuration, the main thing you edit |
| `/share`, `/addons`, `/media` | read and write | other folders apps commonly use, shown as extra roots in the tree |
| `/ssl`, `/backup` | read only | SSH keys for git push; backups can be browsed but not changed |
| Home Assistant API | yes | entity and service autocomplete, template preview, check config, reload and restart |

The UI is only served through Ingress (no open port). Every file path is checked on the server so it can't escape these folders.

## How it compares
- **File editor** (the official app): simple and small, one file at a time. Good for a quick fix.
- **Studio Code Server**: the full VS Code with its extensions, but much heavier.
- **File Editor Pro** sits in between: light and fast, made for Home Assistant config work, with git and Home Assistant actions built in.


## Support
If this saves you time or you just like it, you can buy me a beer 🍺 Thank you!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/T6Y62BTXSZ)

## License
MIT. Issues and ideas: [GitHub issues](https://github.com/Thoky81/ha-file-editor-pro/issues).
