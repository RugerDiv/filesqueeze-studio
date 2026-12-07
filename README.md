# FileSqueeze Studio

Compress PDFs, Word documents, PowerPoint presentations, and raster images in a browser-based workspace. Files are processed in the browser; this project does not upload them to an application backend.

**Live demo:** [file-squeezer-studio.netlify.app](https://file-squeezer-studio.netlify.app/)

![Quick start: clone or download the project, run a local server, open it in a browser, and pull updates](docs/images/quick-start.svg)

## What it can do

- Optimize PDFs with lossless or rasterized compression options.
- Reduce DOCX and PPTX size by re-encoding embedded images and updating the OpenXML package references.
- Process raster images in batches and download the results together.

## Clone, run, and update

This is a static browser app: no package installation or build step is required. Install Git and Python 3 to clone and serve it locally.

On Windows, open PowerShell or the VS Code integrated terminal:

```powershell
git clone https://github.com/RugerDiv/filesqueeze-studio.git
cd filesqueeze-studio
py -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. In VS Code, use **File > Open Folder** to open `filesqueeze-studio`, then **Terminal > New Terminal** to run the command. If `py` is not recognized, use `python -m http.server 8000`. Stop the server with `Ctrl+C`.

On Android with Termux, run:

```sh
pkg update
pkg install git python
git clone https://github.com/RugerDiv/filesqueeze-studio.git
cd filesqueeze-studio
python -m http.server 8000
```

Open <http://127.0.0.1:8000> in the phone's browser. Stop the server with `Ctrl+C`.

To update a clone, run `git pull origin main` from inside `filesqueeze-studio`. A ZIP download is not a Git clone; download and extract the latest ZIP to update it.

## Privacy and limitations

File processing runs in the browser and this repository has no file-upload backend. The page loads Tailwind CSS, PDF.js and its worker, pdf-lib, JSZip, and Google Fonts from public CDNs, so an internet connection is needed to load the app.

Large files can use substantial browser memory. Rasterizing PDFs, converting image formats, removing metadata, and processing animated images can change content or fidelity. Keep an original copy of important files and check exported documents before relying on them.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies retain their own licenses and terms.
