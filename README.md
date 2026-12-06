# FileSqueeze Studio

Compress PDFs, Word documents, PowerPoint presentations, and raster images in a browser-based workspace. Files are processed in the browser; this project does not upload them to an application backend.

**Live demo:** [file-squeezer-studio.netlify.app](https://file-squeezer-studio.netlify.app/)

## What it can do

- Optimize PDFs with lossless or rasterized compression options.
- Reduce DOCX and PPTX size by re-encoding embedded images and updating the OpenXML package references.
- Process raster images in batches and download the results together.

## Run locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. Stop the server with `Ctrl+C`.

## Privacy and limitations

File processing runs in the browser and this repository has no file-upload backend. The page loads Tailwind CSS, PDF.js and its worker, pdf-lib, JSZip, and Google Fonts from public CDNs, so an internet connection is needed to load the app.

Large files can use substantial browser memory. Rasterizing PDFs, converting image formats, removing metadata, and processing animated images can change content or fidelity. Keep an original copy of important files and check exported documents before relying on them.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the separate [Ruger's Prompt Library](https://github.com/RugerDiv/ruger-prompt-library).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies retain their own licenses and terms.
