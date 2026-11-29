# Job Calculator

Phone-first takeoff app for metal roofing and shingles. (Hardie siding is built but hidden for now: set `HARDIE=true` in index.html to bring it back.)

**Live:** https://fusionaicreator.github.io/metal-roof-calculator/

## How it works
1. **Jobs** home: start a metal roof or shingle roof job. Jobs save on the device.
2. **Job setup**: name, material, panel, roof shape (gable, hip or from a report), pitch, waste.
3. **Tap the roof**: a blueprint drawing of the roof. Tap side A or B and punch the length into a big feet/inches keypad (¼ ½ ¾ keys). C matches A, D matches B.
4. **Order list**: squares, panels, trim, closures, screws or clips, underlayment, ice and water, panel lengths to order, and material cost if your prices are set. "Send to supplier" shares or copies it.
5. **Draw faces** (odd roofs): pick "Draw faces" as the roof shape. For each face, tap its corners on the grid (or start from a triangle, trapezoid, rectangle or valley-cut shape), then tap each edge to enter its length and type (eave, hip, valley, rake, ridge, wall), plus the eave-to-peak measurement. A face can have more than one eave piece (for example, an eave split by a bay); the app then asks for the gap across the bay or wing along the eave line. A face with no eave (one that sits on another roof) uses its level bottom edge marked Valley or Wall, with no overhang. Rakes are treated as square to the eave. If the numbers alone can't pin a face down (two shapes fit, or a flat face), the app asks how far one corner is up from the eave. The app fits the drawing to the numbers, warns if they don't close up, and gives that face's cut list with long and short points. Set "How many" for matching faces, and pick the left or right start corner.
6. **Cut list** (metal): each pair of sides gets a panel map and the exact length of every piece, grouped as "4 pcs @ 13' 7" hip cut". Tap a piece when it's cut. "Text cut list to ground guy" shares it.

## Cut list math
- Panels start flush at the left corner of each side.
- Hip pieces: long point = distance up the roof at the panel's far edge × the pitch's rafter factor, plus the overhang past the eave. Rounded to the nearest ⅛".
- The order list adds the "order hip pieces longer by" setting (default 6") to hip pieces and rounds up to the inch.
- The last panel on a side is flagged "rip to X wide" when the eave isn't a whole number of panels.
- Assumes equal pitch on all sides of a hip roof.
- Custom faces: measurements are taken on the roof surface, so pitch isn't needed. The eave sits on the x axis and panels run straight up from it. The drawing is fitted to the measurements by least squares; if a shape isn't fully pinned down by the numbers, the app says which edge to measure. Angle-cut pieces show the long point (cut length) and short point. Hip, ridge and valley trim are split between the two faces they join. Panels start at the far left (or right) end of the eave. Pieces whose long point butts a near-vertical edge are marked "steep cut, check on roof", because a ½" shift of the panel changes them by inches.

## Settings
Supplier prices (panel $/ft, trim $/ft, screws $/bag), hip order extra, trim length, screws per square, underlayment and ice-and-water coverage, shingle coverage.

## Report import
Importing a HOVER / EagleView PDF or screenshot uses Claude, so it only shows up in the Claude-hosted version of the page. On GitHub Pages everything else works.

## Run locally
No build step: `python3 -m http.server 8000`, then open http://localhost:8000.
