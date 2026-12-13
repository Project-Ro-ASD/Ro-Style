## 0017-breeze-ro-slate-buttons

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0016
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - kstyle/breezehelper.cpp (`Helper::renderButtonFrame`: background of non-flat buttons; new local `roTinted`)
- Layer: widget style drawing only
- Reason (Ro-ASD): Ro's second colour "arduvaz" (slate, decided 2026-12-13): the Ro gray tinted toward the accent. The Ro widgets already use it (RoTokens.secondary, Ro-Theme `opacitySecondaryTint` 0.22); the maintainer chose option B for applications: idle, pressed and checked push buttons, combo boxes and tool buttons with a frame use the button colour tinted toward the accent in OKLab (a and b only, 22 %), so lightness and text contrast do not change and the tint follows any accent the user picks. Window, view and header surfaces stay gray; flat buttons and the accent-filled default button (0015) are unchanged.
- Override considered: yes. A colour scheme can only hold one fixed button colour; KDE's `TintFactor` tints every surface and only with a custom accent. The tint has to be computed from the palette's highlight at draw time.
- Upstreamable: no, design-specific.
- Verification: built with 0001-0017 on the 6.8.4 tarball in a Fedora 44 container; kdialog yes/no/cancel in RoDark with the default accent (idle button #393B40 → #31394B) and a red accent #E93D58 (→ #48323A), next to the 0.1.5 style, loaded with QT_PLUGIN_PATH in a test session.
- Upgrade risk: low; one function, every use of the button colour inside it is replaced by the tinted one.
