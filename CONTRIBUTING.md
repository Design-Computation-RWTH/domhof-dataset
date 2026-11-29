# Contributing

This dataset may grow beyond its initial release, for example through (student) projects at Design Computation (DC), RWTH Aachen University. Please read this before adding or changing files.

Contact: Oliver Schulz, schulz@dc.rwth-aachen.de

## Licence of contributions

- By contributing, you agree that your contribution is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Only contribute material you created yourself or for which you hold the necessary rights.
- **Third-party material** (drawings, scans, documents) may only be added with written permission of the rights holder. Add the rights holder and terms to `README.md` and the folder's `LICENSE.md`.
- The permission of the Domkapitel Aachen/Dombauhütte covers only the drawings currently in `plans/`. New drawings from the Dombauhütte require a new permission.

## Privacy

- Pictures must not show identifiable persons.

## File conventions

- Keep the folder structure (`pictures/`, `plans/`, `ifc/`, `graph/`, `source/`). New folders may be added when no existing folder fits. Describe a new folder in `README.md` and give it a `LICENSE.md`.
- Blender files: reference images with paths relative to the repository, do not pack them. Do not commit backup files (`*.blend1`, `*.bpn`).
- No single file larger than 50 MB. Large data such as point clouds belongs in a separate dataset that is linked from `README.md`.

## Authorship

- Every contributor is listed in the authorship table in `README.md`.
- Contributors with a substantial share of a release are named as authors of that release in its citation. The maintainer decides on this before the release.

## Workflow

1. Create a branch and add your files.
2. Update `README.md` (contents and authorship tables), the folder's `LICENSE.md` and the `[Unreleased]` section in `CHANGELOG.md`.
3. Open a pull request. The maintainer reviews rights, privacy and conventions.
4. The maintainer creates releases, sets the version number and publishes the new version on Zenodo.

## Commit messages

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Use for | Version change |
|---|---|---|
| `feat` | new data (pictures, drawings, model versions, graph content) | MINOR |
| `fix` | corrections to existing data | PATCH |
| `docs` | changes to `README.md`, `LICENSE.md` or other documentation | PATCH |
| `chore` | renames, housekeeping without changes to content | none |

Add the folder as scope where it helps, e.g. `feat(pictures): add pictures of the fourth site visit`. Mark changes that restructure folders, rename or remove files or change IRIs in the graph with `!`, e.g. `feat(graph)!: …`. These lead to a MAJOR version.
