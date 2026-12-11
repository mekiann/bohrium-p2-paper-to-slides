# Changelog

## v1.0 — 2026-12-11

Initial release for Bohrium Period 2 `ppt-c7b80f0d`
（论文转学术幻灯片）.

- Spine-first narrative method: problem → gap → idea → key evidence →
  limits; duration/audience slide budget; claim titles; mandatory
  limitations slide (`resources/narrative-playbook.md`).
- Evidence inventory extraction from PDF/text/Markdown
  (`scripts/extract_paper.py`).
- Outline gate: generic-title rejection, bullet discipline, evidence
  requirement, figure/table existence, number traceability, notes and
  budget checks (`scripts/validate_outline.py`).
- Editable deck builder with blank 16:9 and template-master modes,
  labelled figure placeholders, native tables, source footers, speaker
  notes, evidence map CSV and SVG contact sheet
  (`scripts/build_pptx.py`).
- Deck re-opening verification and LibreOffice rendered-preview
  inspection (`scripts/verify_pptx.py`, `scripts/render_preview.py`).
- Computed `result.json`, run log, preflight (text-only package and
  platform file limits).
- Sample paper + full text outputs of a local end-to-end run,
  including a negative test (generic title / invented figure /
  untraceable number all rejected).
