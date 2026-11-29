# Repository instructions

## Scope

This repository supports retro PC game preservation through reusable CD artwork and Canva print-layout skills. It currently contains Markdown instructions, not an application or a game distribution. Do not invent build commands, test suites, or bundled services.

Use `AGENTS.md` as the root Codex instruction filename. Other assistants should read this file explicitly if their runtime does not discover it automatically. For Claude Code, a local `CLAUDE.md` can import it with `@AGENTS.md`.

## Source of truth

- `.agents/skills/cd-artwork/SKILL.md`: artwork generation, historical accuracy, source revisions, and output requirements.
- `.agents/skills/cd-artwork-to-canva/SKILL.md`: fixed Canva template, image placement, sizing, sheet names, and verification.
- `README.md`: installation, platform setup, examples, and prerequisites.
- `LICENSE`: existing repository license; preserve it unless a license change is explicitly requested.

Read the relevant skill completely before performing or modifying its workflow. Keep the canonical skills in `.agents/skills/`. Treat any `.claude/skills/` installation copies as derived files and avoid conflicting edits.

## Working conventions

- Complete clear requests without unnecessary confirmation. Ask only for missing information that affects the result or authorization required by the active tools.
- Preserve unrelated work, accepted images, templates, and previous finished sheets. Make only the requested revision.
- Verify unfamiliar titles, spelling, editions, publishers, and historical details using authoritative sources. Never invent compatibility, product numbers, requirements, awards, or copyright claims.
- Do not add game binaries, disc images, credentials, product keys, or private account data to the repository as part of routine documentation or artwork work.
- Keep generated PNGs in `output/` unless the user chooses another destination. Retain previous revisions and include disc identifiers in filenames. Do not commit generated artifacts unless requested.
- Keep instructions portable: use repository-relative paths in documentation, and do not add one user's absolute filesystem paths.

## Artwork workflow

Use `cd-artwork` when generating or revising labels. Preserve its square canvas, circular boundary, white exterior, centered white hole, and period-appropriate composition. Inspect actual image dimensions, text, logos, faces, and hole clearance. A prompt or an attempted generation is not a finished image.

Use only the image tools available in the current environment, following their editing rules. If generation is unavailable, state the missing capability and distinguish a prepared prompt from generated artwork. Do not silently replace original artwork with a different image.

## Canva workflow

Use `cd-artwork-to-canva` for accepted, user-selected source images. Keep the template and layout defaults in that skill authoritative; do not maintain a second set of geometry constants here.

- Use `template - cd_label`; preserve its US Letter page and original label centers.
- Keep 103% colored-circle coverage, proportional scaling, zero rotation, and source-specific white-margin compensation.
- Pair images in supplied order, upper then lower. Name sheets using the skill's convention and the user's local date.
- Prefer supported connector operations. If the editing schema is opaque, use supported editor controls instead of inventing API operations.
- Reuse a verified layout through copying and replacement, then adjust for the new source margins. Verify both replacements and the saved title.
- After creating, copying, or navigating to a design, allow the editor to finish loading before checking its URL and controls. Use supported readiness checks; if necessary and allowed by the runtime, allow a short bounded wait before the next observation. Do not treat a loading page as a request for the user to confirm an address.
- Recheck the active design URL/title after switching tabs or changing window layout. Refresh accessibility state and screenshots after window bounds change; never reuse stale control IDs or coordinates.
- Follow tool security stops and approval decisions. Never bypass a URL verification failure or report blocked work as completed.
- Inspect the full deselected sheet and confirm Canva saved it. Deliver a link to each finished sheet. Leave printing, print purchases, and public sharing to the user.

## Editing and validation

Keep skill YAML frontmatter valid with accurate `name` and `description` fields. Preserve exact skill names and `SKILL.md` filenames. Keep procedural changes in the relevant skill and update README examples when behavior changes.

For documentation changes, inspect the diff, validate relative links, and verify platform-specific setup against current official documentation. No automated tests or build are currently configured. For artwork or layout changes, visual inspection of the resulting artifact is required; report what was checked and any remaining limitation.

Do not push, publish, or change sharing permissions unless the user requests it. Report local file changes and any external work separately.
