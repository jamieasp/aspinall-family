# Agent Guidelines — Aspinall Family Archive

This repository (`jamieasp/aspinall-family`) is one of two sibling family tree Progressive Web Apps. Its sibling is `jamieasp/thomas-family` (mounted at `/home/antigravity/jamieasp/thomas-family` when both are in the workspace).

## 1. Strict Privacy Boundary
- **Never copy family data between repositories.** All people (`PEOPLE`), places (`PLACES`), migrations, stories, oral history audio (`audio/`), images (`images/`), KML files, and family-specific titles/links belong exclusively to this repository.

## 2. Keep Shared UI, Style, and Functionality in Sync
- Whenever you change **shared UI, styling, layout, icons, favicon, PWA config (`manifest.webmanifest`, `sw.js`, `icons/`), accessibility, or interactive behavior** (People list, Tree/Fan chart, Places map, Modal, Lightbox):
  1. Load the **`family-archive-sync`** skill for the full parity checklist and known intentional differences.
  2. Apply the equivalent change to `/home/antigravity/jamieasp/thomas-family` in the same task (if it is mounted in the workspace), **without** touching any of its family data.
  3. If a change is intentionally specific to `aspinall-family` (e.g., 2018 oral-history audio player or `PLACE_PHOTOS`-only UI), note that briefly so the user knows why it was not mirrored.
- Before pushing UI/feature changes, check `git log -n 5 --oneline` on the sibling repo to avoid introducing drift.
- When adding Tailwind classes to `thomas-family`, remember it currently uses precompiled inline Tailwind CSS (verify any new utility class exists in its `<style>` block).
