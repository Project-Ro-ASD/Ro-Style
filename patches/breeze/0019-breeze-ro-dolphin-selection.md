## 0019-breeze-ro-dolphin-selection

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0018
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44; Dolphin 26.12.0-1.fc44
- Affected upstream files:
  - kstyle/breezestyle.cpp (`Style::drawPanelItemViewItemPrimitive`: selection fill; `Style::polishScrollArea` and `Style::eventFilter`: palette of Dolphin's file view)
- Layer: widget style drawing and the palette of one view (no KIO, file operation or settings logic)
- Reason (Ro-ASD): a selected folder disappeared in Dolphin. Folder icons have the accent colour and the selection was a solid accent fill. Dolphin draws a translucent selection by itself only when the style is named `breeze` (`KItemListWidget::drawItemStyleOption`, `KStandardItemListWidget::usesTranslucentSelection`), so the Ro style has to do it: 22 % accent fill (30 % with the mouse over it) with the accent outline, the strength the Ro widgets use (chosen 2026-12-21 from a side by side comparison of 22 % and 32 %). Dolphin writes the selected name in `HighlightedText` for other styles; the view's `HighlightedText` therefore follows `Text`, also after a colour change. The rename editor keeps the application's `HighlightedText`, its text selection is solid.
- Override considered: yes. No colour scheme can make only this fill translucent, and `breezerc` has no setting for it.
- Upstreamable: no; the matching check in Dolphin is marked for removal after Plasma 6.8, look at it again then.
- Verification: `ro6.so` built in a Fedora 44 container, Dolphin 26.12.0 rendered offscreen: icon view in RoDark and RoLight, a hidden folder and the details view; the palette of the view and of the rename editor, also after a live palette change. Not checked on a real session yet.
- Upgrade risk: medium; depends on the class name `KItemListContainer` and on Dolphin's style name check.
