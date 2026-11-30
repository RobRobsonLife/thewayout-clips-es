# Spanish name clips — render & QA notes (29 Nov 2026)

- Voice: avocado_v2:MAI_03, --language es, register tú. Carrier lines per
  files/spanish-name-clips-plan-20261129.md. Local library only — NOT published.
- 423 names x 7 clips = 2,961 + 24 inviters x welcome_sent = 2,985 MP3s, zero missing.
- Slugs: name lowercased, spaces -> hyphens, accents preserved
  (keeps Cristian/Cristián, Dario/Darío, Yailin/Yailín, Yasmin/Yasmín distinct).
- Inviter michael is spoken as "Sporty" (CRM nickname, per plan).

## Deviations forced by the TTS service
The service refused the exact string "Hola, {N}." for 27 names (welcome_hi only;
all other lines rendered). Same greeting, punctuation variants used per name:
- 19 names: "¡Hola, {N}!"
- Saraí, Yuleidis: "Hola, {N}" (no period)
- Yuleisy: "Hola {N}"
- Yuleima María: "¡Hola, {N}."
- Yuleima, Yuleini, Yuleimy, Yuleisi: "Hola hola, {N}."
Lists: ~/workspace/tmp/nameclips_es_work/welcome_variant*.json

## Respelling (TTS input only, filed under correct spelling)
- Noemí rendered with input "Nohemi" (alternate spelling, same pronunciation):
  the accented input consistently ASR-garbled ("¿No me?"); respelled input
  ASR-confirms cleanly in all 7 clips.

## ASR spot-check (41 clips, faster_whisper small, language es)
33 exact, 2 name-ok/carrier-mishear, 6 flagged then adjudicated:
- José welcome_hi solo flag was an ASR short-clip artifact; stitched with the
  inviter line it reads "Hola José." — cleared.
- Jimena heard as "Ximena" — correct: both spellings share one pronunciation.
- Kevin, Justin (and by extension the plan's risk-5 English names: Brian, Bryan,
  Brandon, Jennifer, Jessica, Ashley, Kimberly, Emily, Anthony, Christopher,
  Michael, Jonathan) are read with Spanish phonetics by the Spanish voice.
  ASR cannot confirm the US-family pronunciation; Kevin Conover's ear is the
  check of record before any respelling pass.
- Yailín: ASR-unconfirmable (heard variously Yelín/Jaleen/Jailin across takes);
  voice rendering is consistent; ships with correct text, flagged for Kevin.

## Batch 2 — backlog expansion to ~1,000 names (2026-11-30)

List: hidden_files/spanish-names-collection-20261129.txt (goal workspace).
Sources cited in that file's header: SSA national + state birth data
1880-2025 / 1960-2025 via Hugging Face mirrors (ssa.gov direct download is
blocked from this network), names.org Spanish-origin top-100 lists,
a curated traditional/modern supplement, and the Census Bureau 2020
top-Hispanic-first-names anchor (all 20 anchor names covered).
Build: starter 423 + 71 (names.org) + 347 (curated) + 164 (SSA state
over-representation fill: index >= 1.10 in NM/TX/CA/AZ, >= 1,000 US births
1960-2025) = 1,005 lines; one duplicate merged (below) -> 1,004 unique
names, 581 of them new. All 581 rendered (7 clips each, same voice/flags/
carrier lines as batch 1). Library now: 1,004 names x 7 = 7,028 name clips
+ 24 inviter clips = 7,052 MP3s, 324 MB. index.json rebuilt and verified
zero-missing on disk. NOT published to GitHub (waits for the Spanish
player hookup), same as batch 1.

Deviations:
- welcome_hi refusals: 16 of the 581 hit the same "Hola, {N}." refusal.
  Variants used: 13 names "¡Hola, {N}!" (Aileen, Amaya, Camille, Gaspar,
  Inaya, Kai, Leila, Lorraine, Luis Víctor, Mariah, Maya, Sonia, Yocelyn);
  Ana Guadalupe "Hola Ana Guadalupe"; Marissa and Clarissa
  "Hola hola {N}." (no comma - the comma form was also refused).
  List: welcome_variant_batch2.json in the work dir.
- Respelling (TTS input only, filed under correct spelling): Daleyza
  rendered with input "Daleisa" - the "yz" sequence ASR-garbled on both
  models ("Dalisa"/"Deleza"); the respelled input (same pronunciation,
  dah-LAY-sah) ASR-confirms in the carrier lines.
- Anahí merge: the build briefly carried both "Anahi" (SSA state data)
  and "Anahí" (curated) as separate lines. Same name; merged under the
  correct accented spelling "Anahí", all 7 clips rendered from the
  accented input, unaccented folder removed.

ASR spot-checks (faster_whisper small, language es; 171 clips across 125
names: every-19th sample, all variant/accented names, risk-5 names):
137 name-recognized outright; 34 suspects adjudicated, most with a
whisper-medium recheck:
- Cleared as ASR artifacts (medium confirms the name): Américo, Ana
  Francisca, Luis Héctor, Zoe. Tadeo cleared by the stitch method
  (solo welcome hears "Hola, todo" on both models; stitched it reads
  "Hola, Tadeo.").
- Correct Spanish phonetics (voice says the name the Spanish way; ASR
  writes the Spanish form): Sophia -> "Sofía", Sylvia -> "Silvia",
  Marissa -> "Marisa" (no double-s in Spanish), Ana Yuliana -> "Juliana",
  Ezequías, Efrén, Adán, Cierra/Sierra, Lynda/Linda, Yocelyn -> "Yoselin",
  Ana Belén, María Esther (ASR merges compounds).
- Same unconfirmable residue class as Yailín: Anahí (heard "Anaí"/"Anay";
  rendering consistent, correct text).
- FLAGGED FOR KEVIN'S EAR (foreign/English-origin names the Spanish voice
  reads with Spanish phonetics - same risk-5 class as batch 1): Aileen,
  Aylin, Mariah, Camille, Madeleine. No respelling applied; Kevin's ear
  is the check of record before any respelling pass.
