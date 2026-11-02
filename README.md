# Job Calculator

Phone-first takeoff app for metal roofing, shingles and Hardie siding.

**Live:** https://fusionaicreator.github.io/metal-roof-calculator/

## How it works
1. **Jobs** home: start a metal roof, shingle roof or Hardie siding job. Jobs save on the device.
2. **Job setup**: name, material, panel, roof shape (gable, hip or from a report), pitch, waste.
3. **Tap the roof**: a blueprint drawing of the roof. Tap side A or B and punch the length into a big feet/inches keypad (¼ ½ ¾ keys). C matches A, D matches B.
4. **Order list**: squares, panels, trim, closures, screws or clips, underlayment, ice and water, panel lengths to order, and material cost if your prices are set. "Send to supplier" shares or copies it.
5. **Cut list** (metal): each pair of sides gets a panel map and the exact length of every piece, grouped as "4 pcs @ 13' 7" hip cut". Tap a piece when it's cut. "Text cut list to ground guy" shares it.

## Cut list math
- Panels start flush at the left corner of each side.
- Hip pieces: long point = distance up the roof at the panel's far edge × the pitch's rafter factor, plus the overhang past the eave. Rounded to the nearest ⅛".
- The order list adds the "order hip pieces longer by" setting (default 6") to hip pieces and rounds up to the inch.
- The last panel on a side is flagged "rip to X wide" when the eave isn't a whole number of panels.
- Assumes equal pitch on all sides of a hip roof.

## Settings
Supplier prices (panel $/ft, trim $/ft, screws $/bag), hip order extra, trim length, screws per square, underlayment and ice-and-water coverage, shingle coverage.

## Report import
Importing a HOVER / EagleView PDF or screenshot uses Claude, so it only shows up in the Claude-hosted version of the page. On GitHub Pages everything else works.

## Run locally
No build step: `python3 -m http.server 8000`, then open http://localhost:8000.
