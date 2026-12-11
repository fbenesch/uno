# Uno Test Fixture: website package v0.06

2026-12-10. Board rev 0.206, firmware fw 0.74.

- `index.html`: the website page (self-contained; loads fonts from Google Fonts). Upload it with `LICENSE.md`, `NOTICE.md` and the `images/` and `downloads/` folders next to it, keeping the folder names, and the picture and download link work as they are.
- `images/fixture-rev0.206-complete.jpg`: 3D render of the fixture with every module and a Uno fitted (used on the page). `fixture-rev0.206-bare-board.jpg`: the bare board, spare. `myrtle-technologies-logo.png`: the Myrtle Technologies logo in the page header (links to myrtletech.com).
- `images/gallery/`: photo gallery pictures (v0.06). Each picture has a `-thumb.jpg` (640 px square, white padding, never cropped) for the grid and a `-large.jpg` (2000 px long edge) for the viewer. The version in each name is the promo photo version it was made from.
- `gallery-snippet-v0.02.html`: the same Photos section on its own (HTML + CSS + JS), for pasting into a live page that already differs from this index.html. Paste it just before the Licence section, add `<a href="#photos">Photos</a>` to the contents list, and upload `images/gallery/` next to the page.
- `downloads/uno-tester-firmware-fw0.74.zip`: the firmware (UnoTester, UnoAgent 0.03, UnoFinal 0.01, R4Agent, tools, README, CHANGELOG, hint table, LICENSE, NOTICE). The fw0.74 drop had no UnoAgent/UnoFinal; they are unchanged since fw 0.63 and were taken from that zip. The test outline and the board coverage table (v0.12, which the firmware README lists) are not in the fw0.74 drop and are left out until current copies exist.

v0.06 (2026-12-10): gallery v0.02: the last picture is now a render of the fixture with every module fitted and no Uno (Frank), replacing the bare-board render.
v0.05 (2026-12-10): Photos section near the bottom: square thumbnail grid (3 across, 2 on phones); click or tap for a large view with previous/next buttons, arrow keys, swipe and Esc. Fixture kit promo photos + bare-board render. Nothing else on the page changed.
v0.04 (2026-12-05): firmware fw 0.74 (R4 WiFi, make auto, save/restore/look-only on the page); Myrtle Technologies logo now part of the package.
v0.03 (2026-12-02): licensed CC BY-NC-ND 4.0 (LICENSE.md, NOTICE.md for third-party parts; also inside the firmware zip), trademark notice on the page.
v0.02 (2026-12-02): "In progress" section removed (Frank).

Left out for now (Frank, 2026-12-02): parts list / BOM and schematics.
Only inspection material is published (firmware source, pictures, specifications, later PDF schematics), never KiCad files or Gerbers (Frank, 2026-12-02).
