# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

See `AGENTS.md` for the project's own conventions (key files, synced-file sources, open-world validation, `schema:contentSize` as string, the dual-context `cdif:physicalDataType` wrapping). The notes below cover what isn't obvious from a first read.

## What this repo is

A **publishing/release repo**, not a source repo. It holds the generated artifacts for the `cdifDataDescription` profile module. Full human-facing guidance and end-to-end examples live in the composing document specs (`doc-discoverydatadescription`, `doc-discoverydatadescriptionstructure`), not here.

## Generated / synced files — do not hand-edit

Three files are produced elsewhere and copied in. Editing them here is wrong; the change belongs upstream.

- **`FrameAndValidate.py`** — generated and synced from the normative `tools/FrameAndValidate.py` in `Cross-Domain-Interoperability-Framework/validation`. The banner at the top carries the source SHA. CI (`.github/workflows/check-frameandvalidate.yml`) fails any PR where this file's body drifts from upstream. To change it: edit the validation repo, then `python tools/sync_frameandvalidate.py --apply` there.
- **`cdifDataDescriptionStructuredSchema.json`** — `python tools/resolve_schema.py cdifDataDescription -o <file>` (run from a metadataBuildingBlocks checkout).
- **`dataDescriptionRules.shacl`** — `python tools/validate_shacl.py cdifDataDescription --emit-shapes <file>` (same).

Source profile dir: `metadataBuildingBlocks/_sources/profiles/cdifProfile/cdifDataDescription/`. Re-sync when the source register changes.

## Validation

```bash
python FrameAndValidate.py examples/exampleCdifDataDescription.json --validate \
  --schema cdifDataDescriptionStructuredSchema.json --frame cdifDataDescription-frame.jsonld
```

The `--schema`/`--frame` flags can be omitted: the script auto-detects the single `*Schema*.json` and `*-frame.jsonld` beside it. Dependencies: `pyld`, `jsonschema` (install with pip). A validation run also checks declared `dcterms:conformsTo` against detected conformance when the validation repo's `detect_conformance.py` is reachable; it degrades to a no-op (not a failure) when it isn't.

## The frame-then-validate pipeline (why FrameAndValidate.py is large)

The JSON Schemas validate a **framed tree**, not raw JSON-LD. `frame_cdif()` runs: canonicalize prefixes → expand → frame with `@embed:@always` → compact → `pick_main_entity` (skip catalog records and `hasPart` members) → `remove_nulls_and_normalize` → restore CDIF-1.1 scalars if the record is 1.x → structure-subtree normalize → `collapse_reference_slots` → prune lone blank-node `@id`s.

Most of the code exists to undo framing artifacts. The recurring one: JSON-LD compaction flattens a single-element array to a scalar, so a property that the schema types as `array` fails whenever a document happens to carry exactly one value. `ARRAY_PROPERTIES` re-wraps those. **When editing that list, the comments are load-bearing** — they record exactly which properties are array-at-every-site (safe to key on name alone) versus array-in-some-contexts-only (must be keyed on `@type`/parent, handled separately in `remove_nulls_and_normalize`). Don't "finish the sweep" by adding scalar-at-some-sites properties. (This is moot locally anyway, since the file is synced from upstream — but it's the first thing to understand when reading it.)

## Version note (conformance URIs)

Current artifacts and examples use **`2.0`** profile URIs (`core/2.0`, `discovery/2.0`, `data_description/2.0`). The pipeline still supports 1.1 documents (it restores 1.1 scalar-vs-array shapes for records that declare only 1.x profiles).

## Branch workflow

- `main` is the current release; GitHub Pages serves it, and it's protected — the merge of a PR **is** the release.
- Do new work on `updates`; merge to `main` when cutting a release, then tag `v1.1.n`.
- `archive202609` is the retained former `reviewRevision202606` branch.
