# Repository Guidelines

## Project Structure & Module Organization

This repository is a document-focused “Projekt Techniczny” organized by discipline:

- `1 - Architektura/` — architectural drawings and descriptions
- `2 - Konstrukcja/` — structural documentation
- `3 - Instalacje sanitarne/` — sanitary/HVAC/plumbing documentation
- `4 - Instalacje elektryczne/` — electrical documentation
- `[zip]/` — distribution archives (deliverables for hand-off)

Keep discipline-specific files inside their folder. Avoid renaming the top-level folders; external references and shared links may depend on them.

## Build, Test, and Development Commands

There is no application build in this repo. Typical work is exporting deliverables and packaging them for delivery.

```powershell
# Create a dated delivery bundle (adjust paths/extensions as needed)
Compress-Archive -Path '.\1 - Architektura\*','.\2 - Konstrukcja\*' -DestinationPath '.\[zip]\PT_2026-03-09.zip' -Force

# Quick scan for temp/backup files before delivery
Get-ChildItem -Recurse -File -Include *.bak,*.tmp,*~ | Select-Object FullName
```

## Naming Conventions & File Hygiene

- Prefer stable, descriptive filenames with revision and date: `EL_Opis_v02_2026-03-09.pdf`.
- Use `YYYY-MM-DD` for dates and `vNN` for revisions; bump revision on any externally shared change.
- Do not commit/archive editor temp files (`*.tmp`, `*.bak`, `~*`) or duplicated exports.
- If you use Nextcloud “online-only” files, ensure folders are available offline before batch operations.

## Validation Checklist (Before Sharing)

- Open exported PDFs and spot-check page order, scale, and readability.
- Ensure title blocks/revision notes match the filename revision/date.
- Put only deliverables in `[zip]/` (avoid source/working files unless explicitly requested).

## Version Control (If Mirrored to Git)

This folder is not currently a git repository (`.git` is absent). If you add git later:

- Use Conventional Commits, e.g. `docs(arch): update room schedule`.
- PRs should include a short scope summary, touched discipline folders, and screenshots/exports when review needs visuals.

## Agent-Specific Instructions

- Treat CAD/PDF/DOCX as binary: minimize churn, avoid mass renames, and don’t “format” files.
- Prefer targeted queries (specific folders/extensions) over full-tree scans; large synced folders can be slow.
