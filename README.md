# Master Project & Skills Inventory

> A 21-page technical dossier and standalone web version cataloguing one author's projects, skill domains and career positioning.

![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![PDF](https://img.shields.io/badge/PDF-AD0C0C?logo=adobeacrobatreader&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-22272E?logo=githubpages&logoColor=white) ![MIT](https://img.shields.io/badge/license-MIT-brightgreen) ![Status](https://img.shields.io/badge/status-complete-brightgreen)

[View online](https://siddhu-123.github.io/project-inventory/) · [Download the PDF](https://siddhu-123.github.io/project-inventory/Master_Project_and_Skills_Inventory.pdf)

## At a glance

| | |
|---|---|
| **What** | Engineering dossier: 15 flagship projects, 38+ deliverables, 14 skill domains, 5 career profiles |
| **Stack** | LaTeX (XeLaTeX), HTML/CSS, Bash build script |
| **Status** | Complete — published snapshot, dated September 2026 in the source |
| **Run it** | Open `Master_Project_and_Skills_Inventory.html` in a browser |

## Features

- 15 flagship initiatives documented with evidence, status labels and empirical results.
- A 14-domain technical skills matrix and 5 resume positioning profiles.
- A separate honest audit of unfinished, partial and concept-only work.
- Resume integrity guardrails listing claims that would overstate the evidence.
- Two formats of the same dossier: a 21-page PDF and a standalone responsive HTML page.
- `build.sh` runs XeLaTeX twice so cross-references and page counts settle.
- GitHub Pages publishes the HTML as the index and ships the PDF alongside it.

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
2. Rebuild the PDF: run `./build.sh` from the repository root.
3. Or compile manually once: `xelatex -halt-on-error -output-directory=. Master_Project_and_Skills_Inventory.tex`.
4. Use two passes when updating cross-references or page counts; this is what `build.sh` does.
5. Deployment is automatic: pushing to `main` runs `.github/workflows/pages.yml` and publishes the HTML and PDF.

## Project structure

```text
project-inventory/
├── Master_Project_and_Skills_Inventory.tex   # LaTeX source of the dossier
├── Master_Project_and_Skills_Inventory.pdf   # Compiled 21-page PDF
├── Master_Project_and_Skills_Inventory.html  # Standalone responsive web version
├── build.sh                                  # Two-pass XeLaTeX build script
└── .github/workflows/pages.yml               # Pages deploy workflow
```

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

## Tech stack

- LaTeX with XeLaTeX, `fontspec`, `tcolorbox`, `hyperref` and `fancyhdr` for the PDF.
- Single-file HTML with embedded CSS and Google Fonts (Inter, JetBrains Mono) for the web version.
- Bash for `build.sh`; GitHub Actions for deployment.

## License

MIT. Build tooling and LaTeX/HTML layout are covered by [LICENSE](LICENSE); the text describes the author's own work.
