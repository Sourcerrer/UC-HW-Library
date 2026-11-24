# UC-HW-Lib — shared hardware library

Shared KiCad library and design building blocks for every module of the Universal Controller family. Each module repo includes this repo as the git submodule `lib/`, pinned to the commit its board revision was designed with, so an old revision reopens exactly as it was built.

## Folders

| Folder | Contents |
|---|---|
| `symbols/` | KiCad symbol libraries (`UC.kicad_sym`, split by category when it grows) for parts not in KiCad's own libraries or that need our fields |
| `footprints/UC.pretty/` | Footprints, each checked against its datasheet land pattern (datasheet revision in the footprint description) |
| `3dmodels/` | STEP models for those footprints |
| `blocks/UC.kicad_blocks/` | KiCad design blocks for circuits several modules share: power stage, stack-bus port, isolated RS-485, isolated CAN-FD, DI / relay / AI / output channels |
| `templates/` | KiCad project templates (title block, board setup, net classes, DRC rules) and production-document templates |
| `jobsets/` | KiCad jobsets for fab outputs (Gerbers, drill, pick-and-place, BOM, PDFs, STEP) |
| `mech/` | Housing models shared by modules (vendor STEP + build123d helpers), e.g. the 45 mm housing of the 4G and GPS-only cards |
| `tools/` | Scripts, e.g. the connector-interface check (netlist against a pin table) |

## Using it in a KiCad project

Every KiCad project sits one level below its module repo root, so every path starts with `${KIPRJMOD}/../lib/`:

- symbols: `${KIPRJMOD}/../lib/symbols/UC.kicad_sym`
- footprints: `${KIPRJMOD}/../lib/footprints/UC.pretty`
- design blocks: `${KIPRJMOD}/../lib/blocks/UC.kicad_blocks`
- 3D models inside footprints: `${KIPRJMOD}/../lib/3dmodels/<file>.step`

## Symbol fields

Every symbol placed on a board carries these fields, which the BOM is generated from:

| Field | Content |
|---|---|
| `MPN` | Manufacturer part number of the fitted part |
| `Manufacturer` | Maker |
| `MPN_Alt` | Second source (same footprint and pinout), if any |
| `LCSC` | LCSC part number, if any |
| `Notes` | Anything the assembler must know |

Parts not fitted in a build use KiCad's own DNP flag. Prices are not kept in schematics: each module repo keeps them in `bom/prices.csv` (INR at 100 units, with source and date).

## Changing the library

Change it from inside a module repo's `lib/` folder, commit and push here, then move the `lib/` pointer in the module repo that needs the change. Other module repos keep their pinned version until they choose to update. A change that alters an already-released board means a new revision of that board.
