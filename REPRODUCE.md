# Reproduce

1. For each year 1998-2026 read https://poderjudicial.pr/tribunal-supremo/decisiones-del-tribunal-supremo/decisiones-del-tribunal-supremo-<year>/
   (table: TSPR number, materia, case number, parties, date, link to the PDF).
2. Download each PDF (one request at a time, about 1.2 s apart), extract the text layer with PyMuPDF, normalise only
   trailing whitespace and runs of blank lines.
3. Hold: PDFs without a text layer (no OCR), protected categories (materia or caption about family, children, sexual
   offences), opinions without a reliable date.
4. One commit per opinion, author and committer date 12:00 -0400 on the opinion date; trailers Kind, Decided, Court,
   Citation, Case-number, Source, Text-source.
