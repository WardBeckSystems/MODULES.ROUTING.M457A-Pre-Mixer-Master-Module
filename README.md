# M457A Pre-Mixer Master Module · Routing

Ward-Beck Systems M457A, 1975|8. Wiki page: [M457A on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/PAGES/M457A.html)

| Folder | What is in it | Files |
|---|---|---|
| [SCHEMATICS/](SCHEMATICS/) | electrical drawings: schematics, functional diagrams, component layouts, wiring | 21 |
| [MECHANICAL/](MECHANICAL/) | front panels, cover plates, metalwork, assemblies; the front panel as vectors | 10 |
| [PINOUTS/](PINOUTS/) | the RTO-144 connector: connection sheets, connector layouts, rear views | 11 |
| [MANUALS/](MANUALS/) | manuals, manual pages, price lists, brochures, documents | 136 |
| [PHOTOS/](PHOTOS/) | photographs of the module | 1 |
| [SOFTWARE/](SOFTWARE/) | program listings, firmware, the plugin | 1 |
| [KICAD/](KICAD/) | KiCad schematics traced from the drawings, the symbol, PCB projects | 9 |
| [OCR/](OCR/) | the note of every file: date, origin, title block, OCR text | 23 |

<!-- module data: tools/module_specs.py, tools/forum_quotes.py -->

**On the WBSps forum (2006|39 - 2014|47):** [3 topics](FORUM.md): what owners and technicians said about it.

## Circuit description

From [1977 - M457A - Pre Mixer Master Module.pdf](MANUALS/1977%20-%20M457A%20-%20Pre%20Mixer%20Master%20Module.pdf) pages 4-5 (read by OCR; check against the pages). As data: [`CircuitDescription.json`](CircuitDescription.json).

<details><summary>Read it</summary>

**H4 57 A PREHIXER HASTER MODULE**

The H4 57A is a dual channel e eevte [che nn el s ' A' and ' 8 '), both channels bef ng I dent f cal lind de s t qned to each accept either a currents o urce orfg i nlltf ng fr OIl a nuebe rof 1445 7: ~:;~~~e r I&amp;odule s o r 1I slgnill1 frO Ila next er nal 600 oh.. blllanced

The channel ' A' MIX o r currents ourc e input enters the llodu lea t pins 8/J. The 600 oh ll EXTERNAL input Is connected t o pfn s 4 / 0. The latter p re u n t s abrIdging load of JOt oh ll to the source. Swftch SW10 allows source selection between the Mil and the EXTERNAL f ne ut.

The output side of SW10 Is followed by a SUlllllfng a llpllf1er consisting of l7 and l8. l8 feeds the s f gu l vfa CS4 to the channel ' A' MASTER LEVEL control RIO, followed fn turn by the 5-101 8 DUlll Booster Allp llffe r.

The channel 'A ' output appears at pfns 17 /U of the lIodu1e edge connector.

Ass ho wn on the Sche llat i c Diagram, the channel '8' signal Isp rocessed Ina si.. 11 ar llan ner.

Power supply dec ou p l fn g fort he 1I0 d ul e isp r o vI de d by CRI, CR2, Rll, R12 a ndC Ito C4.

</details>

<!-- /module data -->

## Mechanical

_Mechanical drawings: front panels, cover plates, metalwork and hardware (-03- drawings), AutoCAD files, each with its `(EXTRACTED).svg` vectors; `<module> - front panel.svg` is the front panel as vectors._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRHNoeXRlWXFlZWM/view?resourcekey=0-FLVY0Rb10y9WRqEexsU-kA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRHNoeXRlWXFlZWM&resourcekey=0-FLVY0Rb10y9WRqEexsU-kA" width="240" alt="1975 - M457A - 457-04-006 - ENG KUVBET PRE-MIXER MASTER MODULE.jpg"></a><br><sub>1975|8 · 457-04-006 - ENG KUVBET PRE-MIXER MASTER MODULE · <a href="MECHANICAL/1975%20-%20M457A%20-%20457-04-006%20-%20ENG%20KUVBET%20PRE-MIXER%20MASTER%20MODULE%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSGs2Tm4xb3dJSkk/view?resourcekey=0-tUF4FJMA0iY8Wf0ZXggLrQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSGs2Tm4xb3dJSkk&resourcekey=0-tUF4FJMA0iY8Wf0ZXggLrQ" width="240" alt="1975 - M457A - 461-03-015 - DUAL BOOSTER AMPLIFIER.jpg"></a><br><sub>1975|8 · 461-03-015 - DUAL BOOSTER AMPLIFIER · <a href="MECHANICAL/1975%20-%20M457A%20-%20461-03-015%20-%20DUAL%20BOOSTER%20AMPLIFIER%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

## 3-D model

[`MECHANICAL/M457A.stl`](MECHANICAL/M457A.stl) (GitHub turns it in 3-D) · [view, change and generate it on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/2026/stl.html?m=M457A)

- **Size:** 55.92 × 209.85 mm panel, 165 mm deep, 3.2 mm plate (the drawing sheet, taken as drawn 1:1)
- **From the drawing:** 6 holes and cut-outs, 0 knobs (front panel: `MECHANICAL/M457A - front panel.svg`)
- the drawn panel is 0.21 wide to high, the size 0.27: placed by its height
- Made by `tools/module_models.py` (→ `MECHANICAL/M457A.model.json`) and `tools/stl/make_stl.mjs` in [WBSps.ca](https://github.com/WardBeckSystems/WBSps.ca); the site makes the same STL from the same JSON.

## Schematics

_Electrical drawings: schematics (-02-), functional diagrams (-01-), component layouts (-06-), wiring (-09-), PCB files (.pcb .dsn), and beside each scan its `(EXTRACTED).svg`: the vectors traced from it._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQjU1b0tKN1hDWjA/view?resourcekey=0-kYCJeFzs7dbWY32G-0kxbg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQjU1b0tKN1hDWjA&resourcekey=0-kYCJeFzs7dbWY32G-0kxbg" width="240" alt="1975 - M457A - 457-01-002 - PRE- MIXER MASTER MODULE.jpg"></a><br><sub>1975|8 · 457-01-002 - PRE- MIXER MASTER MODULE · <a href="SCHEMATICS/1975%20-%20M457A%20-%20457-01-002%20-%20PRE-%20MIXER%20MASTER%20MODULE%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNnJnZDZNT09mbkU/view?resourcekey=0-OBz924TkemovHkLWKm43NQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNnJnZDZNT09mbkU&resourcekey=0-OBz924TkemovHkLWKm43NQ" width="240" alt="1975 - M457A - 457-02-002 - NOIES RIO USE.jpg"></a><br><sub>1975|8 · 457-02-002 - NOIES RIO USE · <a href="SCHEMATICS/1975%20-%20M457A%20-%20457-02-002%20-%20NOIES%20RIO%20USE%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKOHE3NHZlT2JpNjQ/view?resourcekey=0-hFMDYwxA0MhU59WZYrRRPQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKOHE3NHZlT2JpNjQ&resourcekey=0-hFMDYwxA0MhU59WZYrRRPQ" width="240" alt="1975 - M457A - 5-101-02-003 - DUAL BOOSTER AMPLIFIER.jpg"></a><br><sub>1975|8 · 5-101-02-003 - DUAL BOOSTER AMPLIFIER · <a href="SCHEMATICS/1975%20-%20M457A%20-%205-101-02-003%20-%20DUAL%20BOOSTER%20AMPLIFIER%20(EXTRACTED).svg">vectors</a></sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSVZvbXVEMENXM3M/view?resourcekey=0-Ciu3kUvG5C_St46m5PLVSg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSVZvbXVEMENXM3M&resourcekey=0-Ciu3kUvG5C_St46m5PLVSg" width="240" alt="1975 - M457A - 5-106-06-002 - PRE-MIXER MASTER MODUE ECALE LAYOUT.jpg"></a><br><sub>1975|8 · 5-106-06-002 - PRE-MIXER MASTER MODUE ECALE LAYOUT · <a href="SCHEMATICS/1975%20-%20M457A%20-%205-106-06-002%20-%20PRE-MIXER%20MASTER%20MODUE%20ECALE%20LAYOUT%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/17XXLfXemOhF7hAP6ljXSxFvQhl6VXv9q/view" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=17XXLfXemOhF7hAP6ljXSxFvQhl6VXv9q" width="240" alt="1975 - M457A - DOC - 457-02-002 - PRE-MIXER MASTER MODULE SCHEMATIC.png"></a><br><sub>1975|8 · DOC - 457-02-002 - PRE-MIXER MASTER MODULE SCHEMATIC · <a href="SCHEMATICS/1975%20-%20M457A%20-%20DOC%20-%20457-02-002%20-%20PRE-MIXER%20MASTER%20MODULE%20SCHEMATIC%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

## Pinouts

_Pinouts: the RTO-144 edge connector (connection sheets, connector layouts and rear views, strapping), and the pinout / connections drawings made from them. The module root `RTO.json` lists every contact._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKU1cxejQ2bFdNTE0/view?resourcekey=0-k3KAICzqekA6BhLr6f1Ipw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKU1cxejQ2bFdNTE0&resourcekey=0-k3KAICzqekA6BhLr6f1Ipw" width="240" alt="1975 - M457A - 457-04-004 - PRE-MIXER MASTER MODULE CONNECTOR REAR VIEW CALE.jpg"></a><br><sub>1975|8 · 457-04-004 - PRE-MIXER MASTER MODULE CONNECTOR REAR VIEW CALE · <a href="PINOUTS/1975%20-%20M457A%20-%20457-04-004%20-%20PRE-MIXER%20MASTER%20MODULE%20CONNECTOR%20REAR%20VIEW%20CALE%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

Not on Google Drive yet: `M457A - RTO-144 Connections.pdf`

## RTO-144 pinout

Read from 1 pinout picture (each its own `.pinout.json` beside it). Every contact, with where it was read: [`RTO.json`](RTO.json). How a picture becomes this table: [the pinout decision tree](https://github.com/WardBeckSystems/WBSps.ca/blob/main/2026/Engineering/PINOUTS.md).

| Pin | Signal | Kind | Port | Confidence |
|---|---|---|---|---|
| 1 | IC (INTERNALLY CONNECTED) | other |  | high |
| 2 | EXT B IN | in | EXT B IN | high |
| 3 | IC (INTERNALLY CONNECTED) | other |  | high |
| 4 | EXT A IN | in | EXT A IN | high |
| 5 | IC (INTERNALLY CONNECTED) | other |  | high |
| 6 | B MIX IN | bus | B MIX IN | high |
| 7 | N/C | nc |  | high |
| 8 | A MIX IN | bus | A MIX IN | high |
| 9 | N/C | nc |  | high |
| 10 | IC (INTERNALLY CONNECTED) | other |  | high |
| 11 | IC (INTERNALLY CONNECTED) | other |  | high |
| 12 | IC (INTERNALLY CONNECTED) | other |  | high |
| 13 | N/C | nc |  | high |
| 14 | N/C | nc |  | high |
| 15 | N/C | nc |  | high |
| 16 | MIX B OUT | out | MIX B OUT | high |
| 17 | MIX A OUT | out | MIX A OUT | high |
| 18 | N/C | nc |  | high |
| 19 | -25 V | power |  | high |
| 20 | COM | ground |  | high |
| 21 | +25 V | power |  | high |
| 22 | CHASSIS | ground |  | high |
| A | IC (INTERNALLY CONNECTED) | other |  | high |
| B | EXT B IN | in | EXT B IN | high |
| C | IC (INTERNALLY CONNECTED) | other |  | high |
| D | EXT A IN | in | EXT A IN | high |
| E | IC (INTERNALLY CONNECTED) | other |  | high |
| F | B MIX IN | bus | B MIX IN | high |
| H | N/C | nc |  | high |
| J | A MIX IN | bus | A MIX IN | high |
| K | N/C | nc |  | high |
| L | IC (INTERNALLY CONNECTED) | other |  | high |
| M | IC (INTERNALLY CONNECTED) | other |  | high |
| N | IC (INTERNALLY CONNECTED) | other |  | high |
| P | N/C | nc |  | high |
| R | N/C | nc |  | high |
| S | N/C | nc |  | high |
| T | MIX B OUT | out | MIX B OUT | high |
| U | MIX A OUT | out | MIX A OUT | high |
| V | N/C | nc |  | high |
| W | N/C | nc |  | high |
| X | N/C | nc |  | high |
| Y | N/C | nc |  | high |
| Z | N/C | nc |  | high |

## Manuals and documents

_Manuals and manual pages, price lists, RTO-144 connection sheets, brochures, ads and other document scans._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKV1BpMGJVZ2sxOEE/view?resourcekey=0-Egsie09c15ONMoEUp5BVAA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKV1BpMGJVZ2sxOEE&resourcekey=0-Egsie09c15ONMoEUp5BVAA" width="240" alt="1975 - M457A - P001 - Title Page.jpg"></a><br><sub>1975|8 · P001 - Title Page</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKbl9pU0FkYy1NR2c/view?resourcekey=0-o6OXA_ApnHVDpX0cOTCmOQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKbl9pU0FkYy1NR2c&resourcekey=0-o6OXA_ApnHVDpX0cOTCmOQ" width="240" alt="1975 - M457A - P003 - 1-1.jpg"></a><br><sub>1975|8 · P003 - 1-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKakVvQkFkYWNFZlU/view?resourcekey=0-wyHuvt95PIuXiHdrTdHu_w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKakVvQkFkYWNFZlU&resourcekey=0-wyHuvt95PIuXiHdrTdHu_w" width="240" alt="1975 - M457A - P004 - 2-1.jpg"></a><br><sub>1975|8 · P004 - 2-1</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZmpvc3BDYlFnVlE/view?resourcekey=0-fw33fx5uH4JkGQUWwBPomw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZmpvc3BDYlFnVlE&resourcekey=0-fw33fx5uH4JkGQUWwBPomw" width="240" alt="1975 - M457A - P005 - 3-1.jpg"></a><br><sub>1975|8 · P005 - 3-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKMWFMcUlLVy1XUVU/view?resourcekey=0-pcsGYDoRTczpGJfdVJfcfA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKMWFMcUlLVy1XUVU&resourcekey=0-pcsGYDoRTczpGJfdVJfcfA" width="240" alt="1975 - M457A - P006 - 3-2.jpg"></a><br><sub>1975|8 · P006 - 3-2</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdUZrUEtEeVZWQnM/view?resourcekey=0-l4ChIzwMLQaEEZnoND4nDA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdUZrUEtEeVZWQnM&resourcekey=0-l4ChIzwMLQaEEZnoND4nDA" width="240" alt="1975 - M457A - P007 - 3-3.jpg"></a><br><sub>1975|8 · P007 - 3-3</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdkxoZUZieDZoVEU/view?resourcekey=0-FQ15RYN4tCZkfrVWZijhUQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdkxoZUZieDZoVEU&resourcekey=0-FQ15RYN4tCZkfrVWZijhUQ" width="240" alt="1975 - M457A - P008 - 5-101.jpg"></a><br><sub>1975|8 · P008 - 5-101</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKb1lVQW5JaElieE0/view?resourcekey=0-_u2ECRV_zsuBvK7cgE5iNQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKb1lVQW5JaElieE0&resourcekey=0-_u2ECRV_zsuBvK7cgE5iNQ" width="240" alt="1975 - M457A - P009 - 5-101-1-1.jpg"></a><br><sub>1975|8 · P009 - 5-101-1-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKTVhwdEhEdC1MRUk/view?resourcekey=0-15iEjaP__F-fxb3lCsRWnA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKTVhwdEhEdC1MRUk&resourcekey=0-15iEjaP__F-fxb3lCsRWnA" width="240" alt="1975 - M457A - P010 - 5-101-1-2.jpg"></a><br><sub>1975|8 · P010 - 5-101-1-2</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKaENVTUJUNzJ6eUU/view?resourcekey=0-40WGjjRbWVzG2NuJ6gQZtw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKaENVTUJUNzJ6eUU&resourcekey=0-40WGjjRbWVzG2NuJ6gQZtw" width="240" alt="1975 - M457A - P011 - 5-101B-2-1.jpg"></a><br><sub>1975|8 · P011 - 5-101B-2-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKbWY5MzZqRDVRMnc/view?resourcekey=0-oJ4Fl2MAKa8edT7Gox4jIw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKbWY5MzZqRDVRMnc&resourcekey=0-oJ4Fl2MAKa8edT7Gox4jIw" width="240" alt="1975 - M457A - P012 - 5-101B-2-2.jpg"></a><br><sub>1975|8 · P012 - 5-101B-2-2</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKa0FIS3FzYjlIUDQ/view?resourcekey=0-W-Bze1f_yRLd1uEkz9Hshg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKa0FIS3FzYjlIUDQ&resourcekey=0-W-Bze1f_yRLd1uEkz9Hshg" width="240" alt="1975 - M457A - P013 - 5-101B-2-3.jpg"></a><br><sub>1975|8 · P013 - 5-101B-2-3</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKemlIM1c0bk1kNWM/view?resourcekey=0-wOPpJ21S0zyv5OV72SZLKA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKemlIM1c0bk1kNWM&resourcekey=0-wOPpJ21S0zyv5OV72SZLKA" width="240" alt="1975 - M457A - Pre Mixer Master Module.pdf"></a><br><sub>1975|8 · Pre Mixer Master Module</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZjdxV1pJTjIzZTQ/view?resourcekey=0-n_hy25kwjLnivphbC4tn-Q" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZjdxV1pJTjIzZTQ&resourcekey=0-n_hy25kwjLnivphbC4tn-Q" width="240" alt="1977 - M457A - P002.jpg"></a><br><sub>1977|10 · P002</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdWJNQ2J0aHVDdlU/view?resourcekey=0-BTxDEvCTG2UBAshAIYHxoA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdWJNQ2J0aHVDdlU&resourcekey=0-BTxDEvCTG2UBAshAIYHxoA" width="240" alt="1977 - M457A - Pre Mixer Master Module.pdf"></a><br><sub>1977|10 · Pre Mixer Master Module</sub></td></tr>
</table>

## KiCad

_KiCad: a schematic (`.kicad_sch`) traced from each electrical drawing, the module symbol (`.kicad_sym`) and its PCB projects. Traced schematics are the line work only: redraw with symbols over them._

- [1975 - M457A - 457-01-002 - PRE- MIXER MASTER MODULE.kicad_sch](KICAD/1975%20-%20M457A%20-%20457-01-002%20-%20PRE-%20MIXER%20MASTER%20MODULE.kicad_sch)
- [1975 - M457A - 457-02-002 - NOIES RIO USE.kicad_sch](KICAD/1975%20-%20M457A%20-%20457-02-002%20-%20NOIES%20RIO%20USE.kicad_sch)
- [1975 - M457A - 5-101-02-003 - DUAL BOOSTER AMPLIFIER.kicad_sch](KICAD/1975%20-%20M457A%20-%205-101-02-003%20-%20DUAL%20BOOSTER%20AMPLIFIER.kicad_sch)
- [1975 - M457A - DOC - 457-02-002 - PRE-MIXER MASTER MODULE SCHEMATIC.kicad_sch](KICAD/1975%20-%20M457A%20-%20DOC%20-%20457-02-002%20-%20PRE-MIXER%20MASTER%20MODULE%20SCHEMATIC.kicad_sch)
- [1975 - M457A - Pre Mixer Master Module p16.kicad_sch](KICAD/1975%20-%20M457A%20-%20Pre%20Mixer%20Master%20Module%20p16.kicad_sch)
- [1975 - M457A - Pre Mixer Master Module p19.kicad_sch](KICAD/1975%20-%20M457A%20-%20Pre%20Mixer%20Master%20Module%20p19.kicad_sch)
- [1977 - M457A - Pre Mixer Master Module p19.kicad_sch](KICAD/1977%20-%20M457A%20-%20Pre%20Mixer%20Master%20Module%20p19.kicad_sch)
- [M457A.kicad_sym](KICAD/M457A.kicad_sym)
- [index.html](KICAD/index.html)

## Software

- [index.html](SOFTWARE/index.html)

---
Archive: Anthony Peter Kuzub · [WBSps.ca](https://WBSps.ca) · [WBSps.Kuzub.com](https://WBSps.Kuzub.com)
