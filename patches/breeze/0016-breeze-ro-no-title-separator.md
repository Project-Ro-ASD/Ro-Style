## 0016-breeze-ro-no-title-separator

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0015
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - kstyle/breezestyle.cpp (`Style::drawWidgetPrimitive`: the line at the top of a main window without a tools area and of a dialog without a menu or tool bar)
- Layer: widget style drawing only
- Reason (Ro-ASD): Ro-Theme-Docs APP-20h (decided 2026-12-10), following WD-09 (title bar and window share the `bg` colour, one surface). Breeze draws a separator line between the title bar and such windows; with the Ro window decoration it shows as a stray line under the title. The line under a menu bar or tool bar (tools area) stays.
- Override considered: yes. The `_breeze_no_separator` property only exists per main window and must be set by the application.
- Upstreamable: no, design-specific (upstream needs the line with the Breeze decoration).
- Verification: built with 0001-0016; kdialog without the line, Dolphin keeps the line under its tool bar.
- Upgrade risk: low; two removed draw calls.
