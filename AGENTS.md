# Repository Instructions

## Branch and PR Workflow

Use `staging` as the integration branch. Start feature branches from the latest `staging`; isolated worktrees may live under `.worktrees/<branch-name>`. Keep PRs small and reviewable, target `staging`, and keep unrelated features on separate branches. After a dependency merges, update active branches from `staging`. Promote `staging` to `main` only for releases.

## Documents and PDFs

Use the `convert-documents-to-markdown` skill for ordinary text extraction from supported documents (Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV), including text-readable PDFs. For large documents, write Markdown to disk and read only the relevant sections.

Use the `pdf-inspector` skill for PDF classification, scanned or mixed detection, OCR diagnosis, or incomplete extraction. Prefer structured classification, compact Markdown, and page selection when they reduce unnecessary context. When OCR is needed, prefer `pdf2md --ocr auto` so native text is preserved and only routed pages are OCRed.

Do not classify every PDF before ordinary `convert-documents-to-markdown` conversion. Use `pdftotext` only as a plain-text fallback when the normal document tools fail.

Use visual page inspection when the task depends on images, charts, diagrams, layout, or low-confidence OCR. Prefer local parsing and selective OCR.
