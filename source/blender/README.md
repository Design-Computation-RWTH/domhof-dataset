# Blender scene

`Domhof_6.blend` combines the model, drawings and pictures of the dataset in one scene. Saved with Blender 5.2.

All images are **referenced, not packed**, using paths relative to this file (`//../../plans/`, `//../../pictures/`).

## `textures/`

Blender cannot load PDFs as images. The PNG files in `textures/` are raster placeholders for the PDF drawings in `plans/`, used only to display them in the scene:

| Placeholder | Original |
|---|---|
| `textures/Domhof-6_Entwurf_*.png` | `plans/Domhof-6_Entwurf_*.pdf` |

The PDFs in `plans/` are the authoritative versions. Authorship and rights are the same as for the PDFs (see the main `README.md`).
