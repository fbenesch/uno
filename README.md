# Uno Test Fixture: website package v0.13

2026-12-18. Board rev 0.206, firmware fw 0.92.

- `index.html`: the website page (self-contained; loads fonts from Google Fonts). Upload it with `LICENSE.md`, `NOTICE.md` and the `images/` and `downloads/` folders next to it, keeping the folder names, and the picture and download link work as they are.
- `images/fixture-rev0.206-complete.jpg`: 3D render of the fixture with every module and a Uno fitted (used on the page). `fixture-rev0.206-bare-board.jpg`: the bare board, spare. `myrtle-technologies-logo.png`: the Myrtle Technologies logo in the page header (links to myrtletech.com).
- `images/gallery/`: photo gallery pictures (v0.06). Each picture has a `-thumb.jpg` (640 px square, white padding, never cropped) for the grid and a `-large.jpg` (2000 px long edge) for the viewer. The version in each name is the promo photo version it was made from.
- `gallery-snippet-v0.02.html`: the same Photos section on its own (HTML + CSS + JS), for pasting into a live page that already differs from this index.html. Paste it just before the Licence section, add `<a href="#photos">Photos</a>` to the contents list, and upload `images/gallery/` next to the page.
- `downloads/uno-tester-firmware-fw0.92.zip`: the released firmware fw 0.92 (release-0.92, 2026-12-18), with personal names taken out of comments, docs and the fault catalogue's evidence notes (Author: Myrtle Technologies; no code changes), and the release notes v0.02 in place of v0.01: UnoTester, UnoAgent 0.03, UnoFinal, R4Agent 0.06 with both compiled images, signatures/ (fault signature catalogue v0.03), tools, README, CHANGELOG, LICENSE, NOTICE, interpretation table v0.03 and release notes v0.02.

v0.13 (2026-12-18): firmware fw 0.92 (released 2026-12-18) replaces fw 0.89, from the fw 0.92 release notes v0.02 and README: What's new (fw 0.89 list kept underneath, folded), the four results PASS / PASS with note / FAIL / DON'T USE plus CHECK FIXTURE and NOT TESTED, an illustration of the new result screen, phone dashboard text, make auto (16U2 boards classified after the run), commands, status, known limitations, download. Every section now folds open and shut by its heading; links to a section open it, printing opens all, and the contents rail has "Open all sections".
v0.12 (2026-12-17): "Other boards" note under the 13-step table: how SMD, Uno R4 and RedBoard runs differ from the genuine R3 run, and the R4 WiFi's higher current cutoffs (from the fw 0.89 README).
v0.11 (2026-12-17): firmware zip replaced by the cleaned fw 0.89 zip (personal names taken out, Author: Myrtle Technologies). Page text unchanged.
v0.10 (2026-12-17): results section wording: "of unknown condition" moved up; added "about $200 worth of boards kept in service, four of them genuine Arduino R3s".
v0.09 (2026-12-17): results section wording: "16 boards checked in under 20 minutes" in place of "about 30 seconds" per board.
v0.08 (2026-12-17): new section "69 % of used and unknown Arduino Unos back in service" (16 used school Unos, December 2026: 11 passed, 5 set aside with a cause each), linked from the contents list.
v0.07 (2026-12-17): firmware fw 0.89 (released 2026-12-17) replaces fw 0.74, from capabilities fact sheet v0.04 section 10 and release notes v0.02: What's new section; boards table (smd and other full test, only redboard record only); make auto with FTDI and "Wrong make"; new Serial Monitor commands; empty-slot first power-up and baseline in first-time setup; R4 and look-only run times; kit cables; current status of 2026-12-17; known limitations. Personal names taken out of this README.
v0.06 (2026-12-10): gallery v0.02: the last picture is now a render of the fixture with every module fitted and no Uno, replacing the bare-board render.
v0.05 (2026-12-10): Photos section near the bottom: square thumbnail grid (3 across, 2 on phones); click or tap for a large view with previous/next buttons, arrow keys, swipe and Esc. Fixture kit promo photos + bare-board render. Nothing else on the page changed.
v0.04 (2026-12-05): firmware fw 0.74 (R4 WiFi, make auto, save/restore/look-only on the page); Myrtle Technologies logo now part of the package.
v0.03 (2026-12-02): licensed CC BY-NC-ND 4.0 (LICENSE.md, NOTICE.md for third-party parts; also inside the firmware zip), trademark notice on the page.
v0.02 (2026-12-02): "In progress" section removed.

Left out for now: parts list / BOM and schematics.
Only inspection material is published (firmware source, pictures, specifications, later PDF schematics), never KiCad files or Gerbers.
