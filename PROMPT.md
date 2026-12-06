# FileSqueeze maintenance prompt

Maintain this browser-only PDF, OpenXML, and image compression app.

- Inspect the current processing path before changing formats or output behavior.
- Keep user files in the browser; do not add uploads, credentials, or remote file storage.
- For PPTX and DOCX changes, preserve package relationships and content-type declarations when media is replaced.
- Explain lossy PDF rasterization, metadata changes, image format conversion, and browser memory limits honestly.
- Test representative PDF, PPTX/DOCX, and image inputs in a browser when processing behavior changes; verify that downloaded outputs open.
- Report changed files, behavior, and checks performed.
