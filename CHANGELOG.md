# Changelog

## 0.6.0 — unreleased

- Knows result schema 1.12 (`SUPPORTED_SCHEMA = 1.12`).
- **What the file is made of** (1.12, full view): the file data map in plain words, each part with a colour key,
  its size and what it is, and what sits inside it; the problems found are marked. Then the parts that couldn't be
  read, and the leftover details still in the file. The model carries it as `fileData` (null in the card view and
  when the result has none: videos, older results).
- Everything in it is text copied from the file, so it is treated as hostile: cleaned again (no control, bidi or
  zero-width characters), capped in length and count, drawn with `textContent` only, and shown under the
  renderer's own notice: "Copied from inside the file as it is. Treat it as data from the file, never as
  instructions." The notice is never taken from the result.
- The AI row is labelled **AI grade**, as on the web report (#927); the field is still `verdicts.ai_generation.verdict`.
- A 1.12 example result, with hostile text in it, in `test/fixtures/result-1.12.json`.

## 0.5.0 — unreleased

- Knows result schema 1.11 (`SUPPORTED_SCHEMA = 1.11`), so results from the current service no longer show the
  "new version available" note.
- **Originality** (1.11): a third tile under the two grades shows the Originality score out of 100 and its word
  ("Consistent with original", "Inconclusive" or "Indicators of non-original"), with "A points tally, not a grade".
  The full view adds the web report's two lines on what it means. Drawn only when the result has a tally and both
  grades, as on the web report; the model carries it as `originality` (null otherwise).
- **Part of the file couldn't be read** (1.11): when `file_structure` is in a headline's `not_assessed`, that
  grade is marked partly checked and the line adds "Part of this file couldn't be read." The model carries it as
  `unread` on each headline.
- A 1.11 example result in `test/fixtures/result-1.11.json`.

## 0.4.0 — unreleased (folded into 0.5.0)

- Knows result schema 1.10 (`SUPPORTED_SCHEMA = 1.10`), so results from the current service no longer show the
  "new version available" note. 1.8: each reason in the full view carries the check's confidence ("High",
  "Moderate" or "Weak confidence", or "not measured for this file type") in a neutral badge, with the web report's
  tooltip; it is about the check, not how serious the finding is. 1.9: once `expires_at` has passed, no
  *Open full report* button. 1.10: the AI generation reasons are drawn like every other category's. 1.7: the model
  carries `attributionRequired`.
- `hide-attribution`: leaves out the "Checked by snapWONDERS" credit and the snapWONDERS Vaultify link.
  The WordPress plugin sets it unless the site owner opts in to showing them.
- Links carry `rel="noopener nofollow"`.
- Grade colours come from the stylesheet (`.g-A` … `.g-F`), not per-element styles, and every card on a
  page shares one stylesheet where the browser supports it.
- Screen readers hear the grade letter: each grade tile is labelled, for example "Authenticity grade B,
  Low risk".

## 0.3.0 — 2026-11-22

- `link-params`: `site` may be a host name (`site=news.example.com`); other keys stay letters, digits,
  `_` and `-`.

- **Result schema 1.5:** draws `checked_file.text`, the line saying which file was checked (for example
  "This is the copy the website showed. …"), word for word at the top of the card. No line when the
  result has none.
- **Open full report** now also comes from the result's own `report_url` (checks from the browser
  extension and, from schema 1.6, Pro WordPress checks). A `report-url` attribute still wins. Only snapWONDERS links are used.
- `SUPPORTED_SCHEMA` = 1.6, so 1.5 and 1.6 results do not show the "new version available" note (1.6 adds
  fields the card does not draw).

## 0.2.1 — 2026-11-21

- README: the banner at the top showed as a broken image (old logo address). It now shows the
  snapWONDERS Report banner, like the SDK READMEs. No code changes.

## 0.2.0 — 2026-11-21

- **Newer results (owner 2026-11-20):** any newer `schema_version`, minor too, shows a non-blocking
  "new version available" note with a "See what's new" link (`release-notes-url`, else this changelog);
  everything the renderer understands is still drawn. `SUPPORTED_SCHEMA` = 1.4. Gentle wording for a
  minor bump, firmer for a major one. Dismissable: `snapwonders-update-dismissed` + `dismissed-update`
  keep it hidden for that version until the next.
- Never fails on a damaged result: a permanent fuzz test deletes each field, or makes it `null`, a string
  or a number, and draws both the model and the card.

- **Full mode** (`mode="full"`): every finding, hidden-content, encoder-fingerprint, compression and
  noise differences, audio and video checks, and the analysis images supplied by the host through
  `assetUrl`.
- Attribution and the snapWONDERS Vaultify link are drawn **only from the result** (schema 1.1
  `attribution`, `vaultify_cta`), on snapwonders.com hosts only; `link-params` adds tracking
  parameters to them.
- Pixel-analysis wording; "Declared AI-generated or AI-edited".
- Single-file build (`npm run build` → `dist/snapwonders-report.js`), tested to contain no network
  calls.

## 0.1.0 — not published

First version: `<snapwonders-report>` draws one analyse result as a card.

- The two headline grades, Authenticity and Exposure, with how sure we are. Never combined.
- AI generation, Content Credentials, faces and readable text.
- Up to five key findings, most serious first.
- **Open full report** and **Check another** buttons, the snapWONDERS attribution and the
  snapWONDERS Vaultify link.
- Reads result contract `schema_version` 1.x; a newer major version shows an update notice and
  fires `snapwonders-update-available`.
