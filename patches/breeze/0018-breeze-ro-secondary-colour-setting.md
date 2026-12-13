## 0018-breeze-ro-secondary-colour-setting

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0017
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - kstyle/breezehelper.h, kstyle/breezehelper.cpp (`Helper::loadConfig` reads the setting; `Helper::renderButtonFrame` uses it)
  - kstyle/breezestyle.cpp (`Style::configurationChanged`: repaint when only the setting changed)
- Layer: widget style drawing; reads one kdeglobals key, writes nothing
- Reason (Ro-ASD): the Ro second colour (slate, 0017) can be set by the user (decided 2026-12-14): kdeglobals `[Ro] SecondaryColor` = `accent` (default: tint toward the accent), `off` (plain button colour: only gray and the accent), or a fixed `r,g,b` (tint toward that colour, e.g. sage). Ro-Plasma-Setup and System Settings write it and send `KGlobalSettings.notifyChange`; Ro-Theme's RoTokens (widgets) and the Ro tray read the same key. Breeze already reloads its configuration on that signal, but the palette does not change, so open windows are repainted when the value changed.
- Override considered: yes. A colour scheme can hold one fixed button colour only and does not follow the accent.
- Upstreamable: no, design-specific.
- Verification: built with 0001-0018; kdialog in a Fedora 44 VM (loaded with QT_PLUGIN_PATH): accent #31394B, off #373940, sage 95,138,110 → #323B3C; an open dialog switched accent → off → sage live after kwriteconfig6 + notifyChange.
- Upgrade risk: low.
