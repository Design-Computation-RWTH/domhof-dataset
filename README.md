# Dataset Domhof 6, Aachen

As-is dataset of the building Domhof 6 in Aachen, Germany: pictures from site visits, existing and design drawings, and an IFC model.

Created by **Design Computation (DC)**, Faculty of Architecture, RWTH Aachen University (Prof. Jakob Beetz).
Contact: Oliver Schulz, e-mail: schulz@dc.rwth-aachen.de

Version: 1.0.0; Date: 2026-11-29

Compiled as part of the doctoral dissertation of Oliver Schulz at DC.

---

## Contents

```
domhof-dataset/
├── pictures/   100 pictures (JPG)
├── plans/      30 drawings (HB_*, GC_030 as images; Domhof-6_Entwurf_* as PDF)
├── ifc/        IFC model (IFC4, Reference View)
├── graph/      RDF graph linking pictures, plans and model (Turtle)
└── source/     native source files
    ├── Archicad/   Archicad project
    └── blender/    Blender scene + texture placeholders
```

### `pictures/`

| Files | Count | Captured | Note |
|---|---|---|---|
| `picture-1` … `picture-5` | 5 | 2025-10-02 | no storey assignment |
| `picture-eg*`, `picture-og*`, `picture-dg*` | 43 | 2026-10-30 | storey and position number in file name, see `*_Nummeriert.pdf` |
| `picture-visit3-{eg,og,dg}NN` | 52 | 2026-10-30 | storey in file name; contain GPS coordinates |

Storey abbreviations (German): `EG` = ground floor, `OG` = upper floor, `DG` = attic floor.

### `plans/`

Drawings of Domhof 6 from different points in time, including floor plans, views, sections and details. File names do not follow a consistent scheme.

All drawings may only be reused with prior permission, see [Authorship and rights](#authorship-and-rights).

The three `*_Nummeriert.pdf` files are based on drawings by Noëmi Preisler ([Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/)) and show the numbered positions from which the pictures `picture-eg*`, `picture-og*` and `picture-dg*` were taken.

### `ifc/`

- `domhof-6-ifc4-reference-view.ifc`: exported from Archicad 29.2 (IFC4, Reference View 1.2), 20 spaces (`IfcSpace`).
- Export options include: no IFC Base Quantities, no space boundaries, properties set to "All properties". See the IFC header for the full list.

### `graph/`

RDF graph of Domhof 6. It describes how the pictures, drawings and the model of this dataset relate to each other in space.

| File | Content |
|---|---|
| `scene.ttl` | Spaces, pictures, drawings and model as SPOT entities, with DCAT distributions and SOSA camera observations |

File references in the graph use the paths `/assets/images/`, `/assets/plans/` and `/assets/ifc/`. They correspond to `pictures/`, `plans/` and `ifc/` in this dataset.

The drawings `HB_033-05`, `HB_033-08` and `HB_100` are in `plans/`, but not in the graph. The graph does not place them.

### `source/`

Native source files for further editing.

| File | Software | Note |
|---|---|---|
| `Archicad/Domhof 6.pln` | Archicad 29.2 | Source of the IFC model; opens only in Archicad 29 or later |
| `blender/Domhof_6.blend` | Blender 5.2 | Scene combining model, drawings and pictures. Images are referenced relative to this repository, not packed. See [`source/blender/README.md`](source/blender/README.md). |

---

## Authorship and rights

| Files | Author / rights holder | Licence / terms of use |
|---|---|---|
| `pictures/picture-1` … `picture-5` | Oliver Schulz (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `pictures/picture-visit3-*` | Oliver Schulz (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `pictures/picture-eg*`, `-og*`, `-dg*` | Vera Teodora Mandalac (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `ifc/domhof-6-ifc4-reference-view.ifc` | Vera Teodora Mandalac (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `source/Archicad/Domhof 6.pln` | Vera Teodora Mandalac (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `graph/*` | Oliver Schulz (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `source/blender/Domhof_6.blend` | Oliver Schulz (DC, RWTH Aachen) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `plans/Domhof-6_Entwurf_*.pdf` (except `_Nummeriert`) | Noëmi Preisler; rights holder: [Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/) | All rights reserved. Reuse only with prior permission of the rights holder. |
| `plans/Domhof-6_Entwurf_*_Nummeriert.pdf` | Vera Teodora Mandalac (DC, RWTH Aachen), based on drawings by Noëmi Preisler; rights holder: [Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/) | All rights reserved. Reuse only with prior permission of the rights holder. |
| `plans/GC_030` | Felix Kreusch, 1956; rights holder: [Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/) | All rights reserved. Reuse only with prior permission of the rights holder. |
| `plans/HB_028` … `HB_033-10` | H. Sauer, 1957; rights holder: [Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/) | All rights reserved. Reuse only with prior permission of the rights holder. |
| `plans/HB_096` … `HB_102` | unknown author, 1957; rights holder: [Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/) | All rights reserved. Reuse only with prior permission of the rights holder. |

The PNG placeholders in `source/blender/textures/` carry the same rights as the corresponding PDFs in `plans/`.

**All files in `plans/` are not openly licensed.** Requests for reuse go to [Domkapitel Aachen/Dombauhütte](https://dombauhuette-aachen.de/).

Each licence applies only to the files listed in its row. There is no single licence for the dataset as a whole. The same information is given in [`LICENSE.md`](LICENSE.md) and in a `LICENSE.md` in each folder.

## How to cite

> Schulz, O.; Mandalac, V. T.; Preisler, N. (2026): Dataset Domhof 6, Aachen [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24663057
