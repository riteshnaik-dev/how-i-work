# Packet assembly

**What:** put the whole project into one consistent PDF packet, with the supporting files.

**When:** M and L (step C1). Optional for S.

**Fills:** `deliver.md` section 5.

## Order (from `style/packet.md`)

| # | Section | Source file |
|---|---|---|
| 1 | Cover page | New |
| 2 | Contents | Generated |
| 3 | Executive summary | `frameworks/executive-summary.md` |
| 4 | Project Charter | `01-understand/project-charter.docx` |
| 5 | Findings and analysis | Phase B of this stage |
| 6 | What was checked | `03-check/assurance-note.md` |
| 7 | Appendix | Method, assumptions, data sources (`build.md` section 2), research sources, glossary |

## How

1. **Build one Word file** with the sections above, using the styles in `style/documents.md` (Arial theme fonts).
2. **Bring in the charter** as it was approved. If anything changed since, add a line in the appendix, not a silent edit.
3. **Insert charts as images** at text width, each with a headline, subtitle and source line (`style/charts.md`).
4. **Set the header and footer** once, so page numbers run through the whole PDF.
5. **Export to PDF.** Name it `YYYY-MM-DD_project-name_packet_vX.Y.pdf`.
6. **Supporting files** (Excel, slides) use the same project name, date and version.
7. **Move old versions** to `04-deliver/archive/`.

## Rules

- **The packet is a record.** It must stand alone for someone who missed the meeting.
- **Mark drafts** with a DRAFT watermark until the user approves the final.

## Source

- `style/packet.md`, `style/documents.md`.
