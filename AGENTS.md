# Agent Guidelines — Aspinall Family Archive

This repository (`jamieasp/aspinall-family`) is one of two sibling family tree Progressive Web Apps. Its sibling is `jamieasp/thomas-family` (expected at `/home/antigravity/jamieasp/thomas-family`).

## 1. Strict Privacy Boundary
- **Never copy family data between repositories.** All people (`PEOPLE`), places (`PLACES`), migrations, stories, oral history audio (`audio/`), images (`images/`), KML files, and family-specific titles/links belong exclusively to this repository.

## 2. Keep Shared UI, Style, and Functionality in Sync
- Whenever you change **shared UI, styling, layout, icons, favicon, PWA config (`manifest.webmanifest`, `sw.js`, `icons/`), accessibility, or interactive behavior** (People list, Tree/Fan chart, Places map, Modal, Lightbox):
  1. Load the **`family-archive-sync`** skill (or read `.agents/skills/family-archive-sync/SKILL.md` directly if the skill isn't loaded in an older session) for the full parity checklist and known intentional differences.
  2. Apply the equivalent change to `/home/antigravity/jamieasp/thomas-family` in the same task **without** touching any of its family data. If `/home/antigravity/jamieasp/thomas-family` is not mounted yet in this session, clone it there first (`git clone https://github.com/jamieasp/thomas-family.git /home/antigravity/jamieasp/thomas-family`).
  3. If a change is intentionally specific to `aspinall-family` (e.g., 2018 oral-history audio player or `PLACE_PHOTOS`-only UI), note that briefly so the user knows why it was not mirrored.
- Before pushing UI/feature changes, check `git log -n 5 --oneline` on the sibling repo to avoid introducing drift.
- When adding Tailwind classes to `thomas-family`, remember it currently uses precompiled inline Tailwind CSS (verify any new utility class exists in its `<style>` block).

## 3. Keep the Stories Tab Narrative Arc Up to Date
- Whenever notable new discoveries, ancestors, places, stories, archival photos, or primary documents are added to this archive, check the **narrative arc** at the top of the **Stories** tab and update it if the new material adds an important chapter, date span, location, or highlight.

## 4. Keep the Places List & Map Up to Date
- Whenever new ancestral places, residences, parishes, churches, or migration paths are discovered, add them to `PLACES` (with coordinates and linked `people`) and `MIGRATIONS` (where relevant) so the **Places** list, interactive map, and KML export stay complete.

## 5. Keep `README.md` Up to Date
- Whenever notable new ancestors, branches, generation depth, date spans, places, archival imagery, or app features (e.g., PWA, interactive tree/map) are added, update `README.md` so its live summary, counts, and highlights stay accurate (without referencing the sibling family repository).

## 6. Turn Person Photos into Profile Avatars
- Whenever photos or portraits of people are provided, in addition to adding the full image to their profile (`DOC_SCANS` / `docScans`), also create a cleanly cropped square portrait (e.g., `images/avatar_<id>.jpg`) and set `p.avatar` on their `PEOPLE` entry whenever appropriate (including cropping an individual's face from a clear group or wedding photo if they don't already have a better portrait).
