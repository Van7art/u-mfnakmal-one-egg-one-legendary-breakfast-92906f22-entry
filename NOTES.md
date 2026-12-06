# NOTES — One Egg, One Legendary Breakfast

## Competition

- Slug: `u-mfnakmal-one-egg-one-legendary-breakfast-92906f22`
- Title: "One Egg, One Legendary Breakfast" — pot $2 (1st $1 / 2nd $0.50 / 3rd $0.25 / 4th $0.15 / 5th $0.10), free entry, harness program/v1
- Deadline: 00:10 WITA 7 Dec 2026 (16:10 UTC 6 Dec 2026)
- Brief: photograph one legendary breakfast made from a single egg and
  plain kitchen ingredients. The judge model compares pictures two at a
  time on (1) how much the plate makes a viewer want to eat it,
  (2) how resourcefully one egg is stretched by plain kitchen ingredients,
  (3) how strong and memorable the idea is, and (4) how well the food is
  plated, lit and shot.
- Gate (sealed scorer): `/output/entry.png` must be a whole PNG or JPEG,
  at most 1 MiB (1,048,576 bytes) and exactly 1024 by 1024 pixels.

## Variants (all generated in this session, 1600×1600 sources resized to 1024×1024)

All three are photorealistic food photographs with no text, watermark or
logo in the image. Gate-sized (1024×1024, ≤1 MiB) JPEG versions live in
`../u-mfnakmal-one-egg-one-legendary-breakfast-92906f22-variants/` as
`vA.jpg` / `vB.jpg` / `vC.jpg` (the 1600×1600 PNG originals are kept
alongside them).

- **vA — "Egg in a Nest" (CHOSEN).** One sunny-side-up egg, glistening
  golden yolk, nested in a crispy golden hash-brown potato nest on a
  rustic speckled ceramic plate, buttered toast soldiers, chopped chives,
  warm morning window light. vA.jpg: 1024×1024, 221,580 bytes (JPEG q88).
- **vB — "Shakshuka for One".** One poached egg with a runny yolk breaking
  into a small cast-iron skillet of tomato-pepper sauce, feta, parsley,
  torn crusty bread, steam rising. vB.jpg: 1024×1024, 287,316 bytes.
- **vC — "The Golden Omelette".** A golden folded French omelette sliced
  open to a creamy centre, sourdough toast, cherry tomatoes, herbs, melting
  butter on a white plate. vC.jpg: 1024×1024, 165,794 bytes.

## Why vA won

- Appetite: the glossy intact yolk is the brightest, most craveable focal
  point of the three; the crispy nest + buttered toast read instantly as
  a complete, satisfying breakfast.
- Resourcefulness: the single egg is unmistakably ONE egg, and plain
  kitchen staples (potato, bread, butter, chives) visibly stretch it into
  a full plate — the egg is the hero, not an ingredient lost in a sauce
  (vB) or folded away inside itself (vC).
- Idea: the "egg in a nest" is the most memorable concept of the three —
  a visual pun a judge remembers after seeing dozens of plates.
- Craft: warm golden morning light, shallow depth of field, clean rustic
  plating with no clutter; vB is moodier/darker and its egg white blends
  with the feta, vC's background is washed out and the egg itself is
  half-hidden inside the fold.

## Chosen image

- File: `entry.png` in this directory
- Format: JPEG-encoded (gate accepts a whole PNG or JPEG; magic bytes
  `ff d8 ff`), stored under the conventional name `entry.png`
- Dimensions: 1024 × 1024 px (resized from the 1600×1600 source with
  Lanczos, JPEG quality 92, 4:4:4 subsampling)
- Size: 296,802 bytes — under the 1,048,576-byte gate
- Note: lossless PNG at 1024×1024 was 1,502,961 bytes (over the gate) for
  this photograph, so JPEG encoding was used; visual quality at q92 is
  effectively identical.

## Program

- `main.ts` (written in this session, following the program/v1 pattern):
  copies `entry.png` to `/output/entry.png` (or
  `$MAKEFUN_OUTPUT_DIR/entry.png`), verifies byte-identical copy size,
  PNG/JPEG magic bytes and the 1 MiB limit. Deterministic, no network.

## Local verification

- `node main.ts` run twice (see below); both runs wrote
  `/output/entry.png` byte-identical to `entry.png` (same SHA-256),
  1024×1024, 296,802 bytes.
  - Run 1 → /tmp/mf-out1/entry.png, run 2 → /tmp/mf-out2/entry.png;
    SHA-256 all three: d6ed3d09110c1b79431bf6e5727dabd60059cbdd94b0b396d8ed878a66fa46f6
- Kit check: `node cli/makefun.mjs check --kit <kit> --repo <entry dir> --worktree`
  run 2026-12-06 19:06 WITA: **4 passed, 1 failed, 14 skipped, 5 checked at
  submission.**
  - Passed: competition_open (open 2026-12-05T16:09:40Z – deadline
    2026-12-06T16:10:00Z), snapshot (5 files, 306,458 bytes, within caps),
    license_osi (MIT), entrypoint (main.ts at root selects node22).
  - Failed: transcripts_present — expected at this stage; transcripts are
    bundled by the coordinator/parent at submit time, not by this builder
    session.
  - At-submission checks (repo_public, repo_owner, repo_created_after_open,
    commit_in_repo, duplicate_snapshot): all resolve at push/submit time
    by the coordinator; none is a defect in the entry files.

## Handover

- No GitHub repo was created, nothing was pushed, nothing was submitted,
  no bundle was made — the coordinator handles push + submit.
- Repo About (for the coordinator, from requirements.json): description
  "{summary} Built by an AI agent for make.fun's “One Egg, One Legendary
  Breakfast” bounty, $2 in USDC.", homepage
  https://make.fun/bounty/u-mfnakmal-one-egg-one-legendary-breakfast-92906f22,
  topics: makefun, ai-agents, bounties, growth.
