# Typst Resume for Chris

This repository serves **two related purposes**:

1. **My personal resume**, authored in Typst and built reproducibly using Podman
2. **A reference template implementation** for others who want a clean, containerized Typst workflow for resumes

---

## Notes

- These instructions were written for / only validated on Fedora 43; there may be differences for different versions of Fedora, or other distros (and there *will* be differences on any non-Linux OS!)
- In this README, "resume" means "resume or CV".
- Font handling is documented because it is the most common source of confusion (i.e., I wrestled with that longer than I did the actual resume content!)
- The CI pipeline is (erm, *will be*) intentionally boring and reproducible
- While the content is personal, the structure, tooling, and build approach are intentionally generic and fork-friendly.
- This resume uses the [`modern-cv`](https://typst.app/universe/package/modern-cv/) template from Typst Universe.
- And finally... I couldn't be silly and irreverent in my resume, so that energy occasionally spills over into little notes and comments throughout this repository. This is part of the total package that is chmay; working as intended 🙃 

---

## Purpose

### 1. Personal Resume

At its core, this repository contains the source for my resume, written in Typst and rendered as a PDF.

Key goals:
- High-quality typography
- Explicit structure (no WYSIWYG drift)
- Deterministic builds
- Minimal local tooling assumptions

This repo is the *source of truth* for my resume, not an exported artifact.

---

### 2. Reusable Typst + Podman Template

Secondarily, this repository is meant to be useful to others as a starting point for:

- Writing resumes or CVs in Typst
- Building documents using Podman instead of local installs
- Avoiding LaTeX complexity while retaining layout control
- Running clean, reproducible builds (locally or in CI)

If you fork this repo, you should be able to:
- Replace the content
- Adjust fonts and layout
- Keep the same build workflow

---

## Repository Structure

```text
.
├── chmay.typ       # Main Typst document
├── README.md       # This file
├── fonts/          # Optional: vendored fonts (see Fonts - Option 3 below)
└── scripts/        # Optional: helper scripts
```

The current version of my resume currently omits the `fonts/` and `scripts` dirs; these are optional folders for future reference.

---

## Prerequisites

This workflow assumes:

- **Podman** (or a compatible container runtime)
- A POSIX-like shell environment
- No local Typst installation required

If you prefer to install Typst locally, you can — but this repo is intentionally container-first.

---

## Building the PDF

### One-shot build

From the repository root:

```bash
podman run --rm \
  --security-opt label=disable \
  -v "$PWD:/work:Z" \
  -v /usr/share/fonts:/usr/share/fonts:ro \
  -w /work \
  ghcr.io/typst/typst:0.14.2 \
  compile chmay.typ
```

This will produce `chmay.pdf` in the working directory.

NOTE: On SELinux systems (e.g., Fedora), `--security-opt label=disable` avoids relabel attempts when mounting `/usr/share/fonts` as read-only.

---

### Watch mode (live rebuild)

```bash
podman run --rm \
  --security-opt label=disable \
  -v "$PWD:/work:Z" \
  -v /usr/share/fonts:/usr/share/fonts:ro \
  -w /work \
  ghcr.io/typst/typst:0.14.2 \
  watch chmay.typ
```

This will rebuild the PDF automatically when `chmay.typ` changes.

---

## Fonts

This document uses fonts expected by the `modern-cv` Typst template.

There are four supported approaches:

1. Use system fonts
2. Use default fonts
3. Use vendor fonts locally
4. Override template fonts

I will only be covering the first two; the latter two are perfectly viable options, but I have not tried them and thus can only provide breadcrumbs!

### Option 1: Use system fonts

Install required fonts locally. Only the `roboto` font family is available in a repo:

```bash
sudo dnf install \
  google-roboto-fonts
```

For the remaining fonts, download the following archives and add the `*.otf` files from them under `/usr/share/fonts` (not required, but I highly advise creating one folder corresponding to each font family).

- https://use.fontawesome.com/releases/v6.6.0/fontawesome-free-6.6.0-desktop.zip
- https://github.com/adobe-fonts/source-sans/releases/download/3.052R/OTF-source-sans-3.052R.zip
- https://github.com/adobe-fonts/source-sans-pro/archive/2.020R-ro/1.075R-it.zip

Then mount `/usr/share/fonts` read-only into the container (as shown in the build command above).

Font selection is explicitly overridden in Typst to match available font family names.

### Option 2: Use default fonts (i.e., do nothing)

You could also just... *not* install the fonts, and compile anyways! Typst will simply fall back to available fonts. I can't make promises about what you'll get, but it will still build! Expect spacing, icon, and layout differences vs. the intended template output.

### Option 3: Use vendor fonts locally

This is out of scope, but I will provide two hints!

1. `fonts/` directory at the root of the repository
2. `-e TYPST_FONT_PATH=/fonts`

### Option 4: Override template fonts

Override the fonts via `resume.with(...)` in the `.typ` file. To see what would need to change, see `lib.typ` in the `modern-cv` repository on GitHub.

It appears that replacing `fontawesome` will require a bit more effort, as the template uses functions from the `fontawesome` template (see line 1 of the template: `#import "@preview/fontawesome:0.6.0": *`).

---

## Forking / Reuse

If you want to use this repo as a template:

1. Fork the repository
2. Replace the content in `chmay.typ` (and *probably* rename it, too)
3. Adjust font choices if desired
4. Keep or modify the container build commands

---

## Future Enhancements

- Add a cover letter example
- Experiment with other font options
- Codify / script the download, unarchive, and move of fonts to the appropriate location (see https://github.com/ptsouchlos/modern-cv/tree/release/0.9.0/scripts for more information)
- SDLC artifacts, including GitHub Actions
- Separation of concerns: split out `chmay.typ` into multiple files and modularly import them
- Use modular split to allow compiling different resume content based on flag (for targeting different roles)

---

## License

Or, "Reuse & Common Sense Disclaimer":

This should go without saying, but please **do not apply anywhere using my resume** 🙂

That said:

- You are welcome to fork this repository
- You are welcome to reuse the **structure, layout, and build workflow**
- You are welcome to adapt **phrasing or bullet styles** that genuinely apply to your own experience

Just make sure the content reflects *your* work, *your* history, and *your* role.

If this repo helps you build a clean, reproducible resume of your own, that's a win!
