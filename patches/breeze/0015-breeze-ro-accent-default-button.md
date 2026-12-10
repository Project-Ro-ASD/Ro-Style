## 0015-breeze-ro-accent-default-button

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0014
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - kstyle/breezehelper.cpp (`Helper::renderButtonFrame`: default button fill)
  - kstyle/breezestyle.cpp (`Style::drawPushButtonLabelControl`: text role of the default button)
- Layer: widget style drawing only (no settings or input behaviour)
- Reason (Ro-ASD): Ro-Theme-Docs APP-20g (decided 2026-12-10): in an active window the default push button (the one Enter triggers, e.g. Save/Yes) is filled with the accent and its text uses the highlighted text colour, so the main action of a dialog is clear at a glance. Upstream tints the button colour 20 % towards the accent. Hover, focus and pressed states keep upstream's outline and blend.
- Override considered: yes. `breezerc` has no setting for it.
- Upstreamable: no, design-specific.
- Verification: built with 0001-0016; kdialog and a sample dialog in RoDark and RoLight. Text on the accent uses the colour scheme's `Selection` foreground (RoDark #0F1A33 on #7DA2E8, RoLight white on #3059A6).
- Upgrade risk: low; one colour and one text role.
