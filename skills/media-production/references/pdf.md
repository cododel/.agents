# PDF preflight

Choose checks independently. Syntax, extracted text and page paint can disagree.

- [qpdf](https://qpdf.readthedocs.io/en/stable/cli.html) 12.4.4 `--check` uses 0 for clean, 2 for errors and 3 for warnings. Inspect diagnostics before accepting a repaired copy. A structural pass cannot detect missing glyphs.
- Inspect boxes, rotation and page count with pdfinfo, embedding and Unicode maps with pdffonts. Render with [Poppler](https://manpages.debian.org/bookworm/poppler-utils/pdftoppm.1.en.html) `pdftoppm -png -r 120 report.pdf page` or [PyMuPDF](https://pymupdf.readthedocs.io/en/latest/page.html) `page.get_pixmap()`. Poppler page ranges start at 1, Python page indices typically at 0. Check crop versus media box when diagnosing missing margins.
- Compare extracted anchors, amounts and reading order with the source. Inspect page images for overlap, overset, missing graphics, substitution and clipped rows. Scans may have no text layer. Invisible text may extract perfectly.
- Rewrites can invalidate signatures and page assembly can lose form behavior, tags, bookmarks or links. Check required features in the recipient viewer. For redaction remove underlying content and verify extracted data, annotations, attachments and prior revisions in a freshly written copy. A painted rectangle is insufficient.
