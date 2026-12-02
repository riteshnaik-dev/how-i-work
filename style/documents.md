# Documents (Word)

Applies to the Project Charter, memos, reports and the PDF packet. The format is **Word (.docx)**. The full packet is also exported to **PDF**.

## Fonts and sizes

All **Arial**. Set Arial as the theme font for both headings and body.

| Element | Size | Style |
|---|---|---|
| Document title | 18pt | Bold |
| Heading 1 | 14pt | Bold |
| Heading 2 | 12pt | Bold |
| Heading 3 | 11pt | Bold |
| Body text | 11pt | Regular |
| Tables | 9pt (header row bold) | Regular |
| Footnotes, sources, header and footer | 8pt | Regular |

Heading sizes are convention; no standard sets them. Emphasis is **bold** only (Analysis Function, 2021).

## Colours

- **Text:** black (#000000). Headings may use dark blue (#12436D).
- **Table header fill:** light grey (#F2F2F2) with black bold text. No heavy colour blocks.
- **Variance colours** in tables: green #326405 for good, red #B30000 for bad. These are accessible text colours (Analysis Function).
- **Brand colours** come from `_workspace/brand.md`, if it exists.

## Page layout

- **Paper:** Letter or A4, per the user's region (set in `_workspace/brand.md`). Default is Letter.
- **Margins:** 1 inch (2.54 cm) on all sides.
- **Spacing:** single line spacing, 6pt after each paragraph. Text left-aligned, not justified.
- **Bullets:** simple round bullets, one level deep where possible, two at most.

## Cover block

The first page of every document starts with:

| Line | Example |
|---|---|
| Title (18pt bold) | Q3 Marketing Spend Review: Project Charter |
| Subtitle (12pt) | Prepared for: CFO and CMO |
| Prepared by | [role or name] |
| Date | 08 Oct 2026 |
| Version | v1.0 (Draft / Final) |

A full cover page is used only for the packet. Single documents use the cover block at the top of page 1.

## Header and footer

From page 2 onward:
- **Header, left:** document title. **Header, right:** "Confidential: Internal", or the label in `brand.md`.
- **Footer, left:** file name and version. **Footer, right:** "Page X of Y".
- **Drafts:** add a "DRAFT" watermark until the document is marked Final.

This layout is convention; no primary standard sets it.

## Tables

- **Units in the header:** "Revenue ($K)", "Margin (%)".
- **Numbers right-aligned,** text left-aligned. Same decimals in a column.
- **No merged cells.** No vertical lines; use thin horizontal lines only.
- **Totals row in bold,** with a line above it.
- **Notes** as "[note 1]" below the table, not superscripts.
- **Put the key message above the table,** not after it. (Analysis Function, 2021)

## Charts in documents

Follow `charts.md`. Insert charts as images at the text width, each with:
- a headline that states the message
- a subtitle naming the data, unit and period
- a source line underneath

## File naming

See `packet.md`.

## If the agent can't create .docx

Write the document in Markdown with the same structure, and tell the user to paste it into a Word file that uses these styles.
