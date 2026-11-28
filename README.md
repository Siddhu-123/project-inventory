<a id="readme-top"></a>

<div align="center">

<h1>Master Project &amp; Skills Inventory</h1>

<p><b>A 21-page technical dossier and standalone web version cataloguing one author's projects, skill domains and career positioning.</b><br/>
15 flagship projects, 38+ deliverables, 14 skill domains and 5 career profiles, with an honest audit of unfinished work.</p>

<p>
  <a href="https://siddhu-123.github.io/project-inventory/"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![PDF](https://img.shields.io/badge/PDF-AD0C0C?logo=adobeacrobatreader&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-22272E?logo=githubpages&logoColor=white) ![MIT](https://img.shields.io/badge/license-MIT-brightgreen) ![Status](https://img.shields.io/badge/status-complete-brightgreen)

</div>

<p align="center"><img src="docs/screenshots/project-inventory.png" alt="Web version of the Master Project and Skills Inventory" width="900" /></p>

[View online](https://siddhu-123.github.io/project-inventory/) · [Download the PDF](https://siddhu-123.github.io/project-inventory/Master_Project_and_Skills_Inventory.pdf)

## Highlights

- **Two formats, one source of truth.** A 21-page PDF built from LaTeX and a standalone responsive HTML page.
- **Evidence-based status labels.** Every item is marked completed, progress, prototype or concept, with a guide near the start of the LaTeX source.
- **An honest audit.** Section 12 records unfinished, partial and chat-only work rather than hiding it.
- **Resume integrity guardrails.** Section 15 lists claims that would overstate the evidence and five career positioning profiles.
- **Automatic publishing.** Pushing to `main` runs `.github/workflows/pages.yml`, which ships the HTML as the index and the PDF alongside it.

## Features

- **15 flagship initiatives.** Documented with evidence, status labels and empirical results.
- **Skills and positioning.** A 14-domain technical skills matrix and 5 resume positioning profiles.
- **Separate honest audit.** Unfinished, partial and concept-only work is catalogued on its own.
- **Integrity guardrails.** Claims that would overstate the evidence are listed explicitly.
- **Two formats.** A 21-page PDF and a standalone responsive HTML version of the same dossier.
- **A settled build.** `build.sh` runs XeLaTeX twice so cross-references and page counts settle.
- **Pages deployment.** GitHub Pages publishes the HTML as the index and ships the PDF alongside it.

## How it works

```mermaid
flowchart LR
  A["Project evidence and status labels"] --> B["LaTeX source"]
  A --> C["Standalone HTML"]
  B --> D["build.sh two XeLaTeX passes"]
  D --> E["21-page PDF"]
  C --> F["pages.yml assembles site"]
  E --> F
  F --> G["GitHub Pages"]
```

The dossier is written once in LaTeX, and `build.sh` runs XeLaTeX twice so cross-references and page counts settle. The HTML page is a standalone responsive version of the same content. On a push to `main`, `.github/workflows/pages.yml` copies the HTML to `site/index.html`, places the PDF alongside it and publishes the result through GitHub Pages. Each item carries an evidence-based status label explained in a guide near the start of the LaTeX source.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Dossier content and 21-page PDF | ✅ Done | Compiled from the LaTeX source with XeLaTeX |
| Standalone HTML version and Pages deployment | ✅ Done | HTML is copied to `site/index.html` by the workflow |
| Skills matrix, positioning profiles and integrity guardrails | ✅ Done | Sections 13 and 15 of the dossier |
| Unfinished / concept work audit | ✅ Done | Section 12 records the honest status of each item |
| CosyVoice 2: real reference audio and end-to-end WAV verification | 🚧 In progress | Marked prototype in the dossier; Hindi/Telugu experimental |
| SiamFC: quantitative benchmarking on ground-truth datasets | 🚧 In progress | Tracking logic implemented; benchmark incomplete |
| LJSpeech: acoustic model training and vocoder inference | ⏳ Planned | Data cleaning and text normalization done; training not executed |
| English-Proficiency app: curriculum, backend and hosting | ⏳ Planned | React interface and Web Speech API demo only |

## Quick start

Prerequisites: a browser for the HTML version; a TeX distribution providing `xelatex` (the source uses `fontspec` and the Helvetica Neue / Menlo fonts) for the PDF.

1. Read the web version: open `Master_Project_and_Skills_Inventory.html` in a browser.
2. Rebuild the PDF from the repository root:

   ```sh
   ./build.sh
   ```

3. Or compile manually once:

   ```sh
   xelatex -halt-on-error -output-directory=. Master_Project_and_Skills_Inventory.tex
   ```

4. Use two passes when updating cross-references or page counts; this is what `build.sh` does.
5. Deployment is automatic: pushing to `main` runs `.github/workflows/pages.yml` and publishes the HTML and PDF.

## Project structure

<details>
<summary><b>Project structure</b></summary>

```text
project-inventory/
├── Master_Project_and_Skills_Inventory.tex   # LaTeX source of the dossier
├── Master_Project_and_Skills_Inventory.pdf   # Compiled 21-page PDF
├── Master_Project_and_Skills_Inventory.html  # Standalone responsive web version
├── build.sh                                  # Two-pass XeLaTeX build script
└── .github/workflows/pages.yml               # Pages deploy workflow
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| PDF | LaTeX with XeLaTeX, `fontspec`, `tcolorbox`, `hyperref` and `fancyhdr` |
| Web | Single-file HTML with embedded CSS and Google Fonts (Inter, JetBrains Mono) |
| Build | Bash for `build.sh` |
| Deployment | GitHub Actions publishing to GitHub Pages |

## Configuration

- The dossier labels each item with an evidence-based status: completed, progress, prototype or concept, explained in a guide near the start of the LaTeX source.
- Evidence links pointing to local machine files were removed from this public copy, so some items are described without a link.
- Projects with their own public repository are linked from the [portfolio](https://siddhu-123.github.io/portfolio/) rather than duplicated here.
- The dossier explicitly frames SA Water work as literature-led research (not a deployed system), benchmark coursework as research models (not clinical deployment) and the NFT search work as a paper plus patent-style draft (not a granted patent).

## Results

Numbers below come from the dossier itself:

- RGB-D plant segmentation: validation IoU ≈ 0.982 and F1 ≈ 0.991 (DeepLabV3+ with ResNet34).
- Image deblurring: NAFNet improved PSNR by +3.86 dB over the compared restoration.
- YOLOv8n detection: blurred mAP rose from 0.256 to 0.383 after fine-tuning; post-deblurring mAP rose from 0.373 to 0.520. CPU latency tradeoffs are documented in the report.

## License

MIT. Build tooling and LaTeX/HTML layout are covered by [LICENSE](LICENSE); the text describes the author's own work.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
