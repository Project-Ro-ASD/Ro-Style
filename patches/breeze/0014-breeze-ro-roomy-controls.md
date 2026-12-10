## 0014-breeze-ro-roomy-controls

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0013
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - kstyle/breezemetrics.h (`Button_MarginWidth` 8 -> 12 on top of patch 0004, `Button_MinWidth` 80 -> 96, `LineEdit_FrameWidth` 6 -> 9, `ComboBox_FrameWidth` 6 -> 9)
- Layer: widget style drawing constants only
- Reason (Ro-ASD): Ro-Theme-Docs APP-19 (revised 2026-12-10 after a side by side comparison in a sample dialog, Dolphin, Dolphin settings and System Settings): roomier push buttons, and line edits and combo boxes as tall as a push button, so dialogs look less dense next to Plasma popups. Layout margins and spacing still stay at Breeze's values.
- Override considered: yes. No setting exists for these metrics in `breezerc`.
- Upstreamable: no, design-specific.
- Verification: built with 0001-0016 on the 6.8.4 tarball in a Fedora 44 container; rendered in kdialog, Dolphin, the Dolphin settings dialog and System Settings (Fonts) next to the 0.1.5 style. Known effect: forms grow; the System Settings Fonts page needs a scroll bar on a 1280x800 screen, accepted by the maintainer.
- Upgrade risk: low; four constants.
