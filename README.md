# Candle holder builder

**Live site: https://candles.dasistkunst.com**

A free website for designing your own modular tealight holders and downloading STL files for 3D printing. Every ZIP includes an illustrated PDF with fire safety, printing and assembly instructions. Everything runs in the browser, no server needed.

> **Plastic burns.** Use only tealights in aluminium cups, the size picked on the site or taller. The metal rim must stand 5 mm above the plastic. Never use ordinary candles, tealights without a cup, or tealights in plastic cups. Never put one candle under another: turn the arms apart and leave at least 10 cm of free space above every flame. Never leave a flame unattended.

## How it works

- The whole site is one file, `index.html`. Part geometry is in `<script id="geom">`, sizes in millimetres.
- three.js 0.180.0 (MIT), the fonts Onest and Unbounded (OFL) and the GoatCounter script (ISC) are served from this repository. The page loads nothing from third parties; visit counts go to GoatCounter, without cookies.
- Every segment, arm and top is 45 mm wide, so parts from different sets fit together.
- Joint: Ø16 × 8 mm peg with four crush ribs, socket with a 45° cone ceiling, channel for an Ø8 mm rod. Defaults: 0.2 mm clearance, 0.25 mm ribs.
- Recess depth follows the tealight: the rim of the cup always stands 5 mm (`LIP`) above the plastic.
- The site address is engraved 0.6 mm deep into the underside of every base (`MARK`, `SITE`) and written into the STL header.
- A set is stored in the link after `#s-` and in the browser.
