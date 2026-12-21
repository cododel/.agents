# Reflow and repeatable reports

Choose [Typst](https://typst.app/docs/reference/text/text/) for reusable typesetting, print CSS for existing HTML, or [ReportLab Platypus](https://docs.reportlab.com/reportlab/userguide/ch5_platypus/) for Python data pipelines. Fixed coordinates suit fixed forms. Flowing text needs measured space.

- Test the longest localized heading, unbreakable strings, currency, missing values and a table spanning pages. Keep headings with the first paragraph, repeat column labels and allow oversized groups to split. Recheck page references after reflow.
- Use available fonts covering actual scripts and weights. Verify shaping and fallback with real names, minus signs and symbols. Compare both text extraction and rendered glyphs. For HTML wait for fonts, charts and images under print styles. Check page size, margins, print backgrounds and browser headers.
- Generate totals and charts from the same data. Reconcile visible figures with inputs after rounding. Render the actual PDF and inspect page breaks, footers, clipping and blank pages. Keep source, data dependencies and licensed resources together when regeneration matters.
