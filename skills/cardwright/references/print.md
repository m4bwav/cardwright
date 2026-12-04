# Print and play

<!-- harvestwright: as-render-to-images https://github.com/anthropics/skills/tree/6e83444/skills/docx tier - 2026-12-04 (proof pages as images) -->

- Poker size 63x88 mm (2.5 x 3.5 in). Bridge 57x88 mm, tarot 70x120 mm, mini 44x63 mm.
- Bleed 3 mm (1/8 in) each side; keep text and key art 3 mm inside the trim (safe area).
- 300 DPI: trim 744x1039 px; with bleed 815x1110 px.
- 3x3 poker cards fit Letter and A4 portrait. Print at 100% scale. Print houses (The Game Crafter, MakePlayingCards) want one file per card with bleed and no marks; home printing wants sheets with crop marks.
- Card stock: 250 to 300 gsm, or paper in sleeves with an old card behind.
- Proof on screen before paper: render the finished sheet PDF to page images (`pdftoppm -r 100 -png deck.pdf proof`, Poppler) and look at every page image, not the PDF viewer's thumbnails. Check that each page holds nine cards, crop marks sit on the trim lines, no card is blank, cut off or repeated, and in duplex runs each back page mirrors its front. Cheaper than a wasted sheet of card stock; the test sheet then checks only scale and colour.
