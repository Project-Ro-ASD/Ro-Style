## 0013-breeze-preserve-portal-header-palette

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (commit dcb00fd was used for the Qt6 build check)
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - `kstyle/breezetoolsareamanager.cpp` (`ToolsAreaManager::configUpdated`)
- Layer: Qt widget style palette integration only; no KIO, file operation, input or settings UI logic is touched.
- Reason (Ro-ASD): In Qt6 sandboxed applications, xdg-desktop-portal can provide the application palette while `KDE_COLOR_SCHEME_PATH` is unset. When no `[Colors:Header]` group is configured, the default `KColorScheme::Header` fallback overwrites the portal `Window` and `WindowText` brushes, making dark menu header text unreadable. The patch preserves the portal palette in that case and retains configured KDE Header behavior.
- Override considered: no; the behavior is in Breeze source and cannot be expressed by Ro theme colors or `breezerc`.
- Upstreamable: yes; a matching upstream patch is prepared as local commit `455c909` for a KDE Breeze merge request.
- Verification: Qt6 `breeze6` target configured and built successfully with `-DBUILD_QT5=OFF -DBUILD_TESTING=OFF -DWITH_DECORATIONS=OFF` in KDE SDK 6.11. Isolated tests cover empty/default `kdeglobals`, explicit `[Colors:Header]`, and a valid color scheme path. Empty/default portal dark palette remains `#1e1f21` / `#edeef0` with a measured WCAG contrast of 14.208:1. `git diff --check` passes.
- Upgrade risk: medium; this changes Qt6 menu/toolbar palette handling only when the portal supplies a palette and no explicit Header color group exists. Re-test the patch against each Breeze/Plasma upgrade and retain the Qt5 path unchanged.
