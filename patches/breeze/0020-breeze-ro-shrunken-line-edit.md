## 0020-breeze-ro-shrunken-line-edit

- Upstream repository: https://invent.kde.org/plasma/breeze.git
- Upstream base tag/commit: v6.8.4 (release tarball https://download.kde.org/stable/plasma/6.8.4/breeze-6.8.4.tar.xz), applied after 0001-0019
- Fedora 44 package version checked: plasma-breeze-6.8.4-1.fc44
- Affected upstream files:
  - kstyle/breezemetrics.h (new `LineEdit_MinimumFrameWidth` 6)
  - kstyle/breezestyle.cpp (`Style::drawFrameLineEditPrimitive`: limit below which no frame is drawn; `Style::lineEditContentsRect`: text margin of a shrunken field)
- Layer: widget style drawing
- Reason (Ro-ASD): Breeze draws a line edit as a plain square fill when it is lower than the font plus twice `LineEdit_FrameWidth`. Patch 0014 raised that width from 6 to 9, so fields that a full page shrinks a little (System Settings, Wi-Fi & Networking, 802.1x Security) lost their round corners while Breeze keeps them. The limit uses Breeze's own 6 again; the size of a normal field does not change.
- Override considered: yes. `breezerc` has no setting for it.
- Upstreamable: no; it only undoes a side effect of 0014.
- Verification: `ro6.so` built in a Fedora 44 container and loaded in System Settings 6.8.4 on a Fedora 44 virtual machine: of the four tabs of a wired connection only the shrunken fields of 802.1x Security changed. A field that is even lower (Password on that page) is still a plain fill, as in Breeze.
- Upgrade risk: low.
