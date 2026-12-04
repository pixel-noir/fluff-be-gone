# Changelog

## 1.1.5 — 2026-12-04

- Directory resubmission: banner and demo images removed from the plugin and the READMEs, since the automated review refuses images it cannot check. No change to the skill's behaviour.

## 1.1.4 — 2026-12-04

- README (EN and FR): the manual install block (`git clone` then `cp -r`) is replaced by plain download instructions, to pass the directory's download-and-execute check. Install via `/plugin marketplace add` is unchanged.

## 1.1.3 — 2026-12-04

- Directory resubmission: unused `assets/header.png` removed. No change to the skill's behaviour.

## 1.1.2 — 2026-11-30

- README (EN and FR): banner and animated demo now ship as PNG and GIF instead of SVG, to meet the plugin directory rules. Animations unchanged.

## 1.1.1 — 2026-11-29

- README (EN and FR): SVG banner and animated demo (`assets/banner.svg`, `assets/fluff-demo.svg`), install section split by agent, complete list of stop phrases.
- Word counts fixed in the README tables and in `SKILL.md` examples (the "before" example is 60 words, not 64; the "after" is 22, not 25). The FR table now counts the FR example (32 → 22).
- No change to the skill's behaviour.

## 1.1.0 — 2026-11-28

- `ultra` is now TL;DR: a one-sentence answer first (`**TL;DR:**`), then 3 lines max for the next step. The *why* only on request.
- README (EN and FR) and examples updated to match.

## 1.0.1 — 2026-11-21

- Banner shipped as PNG and plugin icon added, to pass Claude directory validation.
- Skill description quoted in the frontmatter.

## 1.0.0 — 2026-11-21

- First release: `lite`, `full` and `ultra` levels; English and French triggers; never-cut safety rules; drift guard.
