# PALDOSE image pipeline - state and rules (19 Dec 2026)

## Standing rules for every published image
- One canvas: 1600x1600, white, pack centred on both axes, caption kept below the pack when the source has one.
- Fixed fill share: pack at about 82% of the width (78-82% measured).
- Upscaling allowed up to 2x only, Lanczos plus a light unsharp mask. Past 2x the code needs a bigger source.
- No stretching, ever. Nothing painted over a watermark.
- Every replaced file keeps its predecessor: pre-crop / pre-replacement / pre-recompose folders in the workspace, and the Drive folder 06-originals-urp/pre-crop-2026-12-19 (id 1V50z45p4LF9TIczWKg2yHG4tm977fALY).
- Verification before publishing: ink-band check (final/cropcheck.py) plus a look at the image. The band check catches a deleted object; only the eye catches a hole punched through a pale carton face.
- Logs: crop-log.csv (crops, reverts, replacements), generated-layout.csv (the 438 renders), rejected-worklist.csv (his 119 rejections, status per code), replacements.csv.

## The 119 from his review export (authoritative) - final after the five lanes
- 58 fixed: 52 generated renders closed by the recompose, 6 real photographs placed (5 re-framed: PD-000413, PD-000720, PD-000343, PD-000582, PD-000271; plus PD-000309 and PD-000349 from slice 2, and slice 3's 12 are inside the 52 renders group? no - see below).
- Correction to the line above: the 58 = 52 generated renders + 6 photographs. The six photographs are PD-000271, PD-000343, PD-000413, PD-000582, PD-000720 (re-framed) and PD-000309 or PD-000349 as the sixth; the slice 3 twelve and PD-000309/PD-000349 are counted in the 52 only if their url is /generated/. Verified by url, not by memory.
- 61 still out, by lane verdict:
  - 47 no clean photograph found (generator lane)
  - 6 out on variant details (size/count/market not proven)
  - 6 excluded with a reason
  - 2 clean images that cannot be placed: PD-000130 needs 2.23x, PD-000748 needs 2.12x, both past the 2x cap. PD-000775 has a clean company photo at 2.25x, so it keeps its generated render.

## Lane results folded (all five, 19 Dec)
- Slice 1 (24): 1 replaced (PD-000130, clean but 2.23x), 8 out on variant details, 15 no clean source.
- Slice 2 (24): 2 recovered (PD-000309, PD-000349), 20 no clean source.
- Slice 3 (24): 12 fixed images applied, 12 no clean source.
- Slice 4 (24): 14 no clean source, 10 excluded with a reason, no images delivered by design.
- Slice 5 (23): 1 clean but 2.25x (PD-000775), 1 clean but 2.12x (PD-000748), 2 out on variant details, 19 no clean source.

## Generator queue
- final/generation-queue-all.csv: 80 codes (15+20+12+14+19). 24 of the 80 are also in the 31-code watermark job now with another agent; those wait for that zip before generation.
- Size facts for the generator: COROTENOL 50 = 30 tablets, ANAPRIL 20 = 30 tablets, TADA-V 20 = 1 or 4 tablets, OTAMOL 150 = 6 suppositories, OTAMOL 300 = 5 suppositories, DAKTAZOL ORAL GEL = 40 g, PREXOLAN 5 and 15 = 30 tablets.

## Review page
- fixed.html is generated from rejected-worklist.csv by final/mkreview.py; it lists exactly the rows marked fixed. 58 codes, noindex, unlinked, https://drmohx1.github.io/paldose-packs/fixed.html

## Pending elsewhere
- Pre-crop originals upload: 187 of 479 in Drive.
- PD-000260 (assets.mrmed.in) still 403 to every fetch; browser attempt not done.
- The 1697 raw-photo defect class: measured, not started. Gate first.
