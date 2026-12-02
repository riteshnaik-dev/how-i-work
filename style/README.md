# Style guide

One style for everything the framework produces, so the final packet reads as one piece of work. Every stage follows these files whenever it creates a document, spreadsheet, slide or chart.

## Files

| File | Covers |
|---|---|
| `writing.md` | Plain language, answer first, numbers, units, dates, variance commentary |
| `documents.md` | Word documents: fonts, headings, layout, header and footer, tables |
| `spreadsheets.md` | Excel: fonts, sheet order, colour coding, number formats, checks |
| `charts.md` | Chart choice, plan vs. actual notation, colours, labels |
| `slides.md` | Action titles, layout, font sizes, footers |
| `packet.md` | Order of the final packet, file naming, versions |

## The hard rule

**Arial everywhere.** Documents, spreadsheets, slides and charts all use Arial. In Excel, data cells are always **Arial 10**. Titles and headers may be larger.

**Watch the defaults.** Office defaults to Aptos or Calibri, so set Arial in:
- the Word and Excel theme fonts
- the slide master
- chart templates

Otherwise new elements revert to the default.

## Order of precedence

1. **`_workspace/brand.md`** (local, company-specific). Logo, brand colours, legal footer, and any company rules. It overrides the defaults here.
2. **This folder.** The generic defaults.

The brand file may change colours and logos. The Arial rule stays unless the user changes it in their own `brand.md`.

## Sources

The rules come from:
- the ICAEW Financial Modelling Code and its 20 Principles (2024)
- the FAST Standard (02c, 2019)
- IBCS (v1.2 and v2.0, 2026)
- the UK Government Analysis Function guidance on charts, colours, spreadsheets and writing about data (2021 to 2026)
- the SEC Plain English Handbook (1998)
- the ONS service manual
- common banking and consulting conventions (Wall Street Prep, CFI)

Each file marks rules that are **convention**, meaning common practice with no governing standard, and the places where sources **conflict** and a choice was made.
