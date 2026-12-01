# Merging Jenny into Ellie ("all-in-one Ellie") - plan and status

Goal: Ellie stays the base character and gains Jenny's extra animations/scenes.

## Phase 1 - DONE (data only, no behaviour change yet)
`animations/ellie/ellie.animation.json` now also contains Jenny's 20 animations that Ellie did
not have, renamed `animation.jenny.X` -> `animation.ellie.X` (42 -> 62 animations). Ellie keeps
her own version of the 17 animations both characters share. Nothing calls the new animations yet,
so the game plays exactly as before.

Added: blowjobintro, blowjobsuck, blowjobthrust, blowjobcum, doggystart, doggywait, doggygoonbed,
doggyslow, doggyfast_soft, doggyfast_hard, doggycum, paizuri_start, paizuri_slow, paizuri_fast,
paizuri_cum, payment, wave, wave_idle, fhappy, fortnite.

## Why animations alone are not enough (Phase 2 = code port, NOT done)
1. Scenes are driven by marker events inside the animations (`sound_effects` keyframes). The 20 new
   animations contain ~65 markers (e.g. *MSG1..n = voice line + chat text, *Done = advance to next
   state, sexUiOn, *BlackScreen, boobjob_camera, drawItems/removeItems, paymentDone).
   `JennyEntity.registerControllers` handles them; `EllieEntity` does not, so they must be ported.
2. Jenny-only actions (enum `Action`): STARTBLOWJOB, SUCKBLOWJOB, THRUSTBLOWJOB, CUMBLOWJOB,
   STARTDOGGY, WAITDOGGY, DOGGYSLOW, DOGGYFAST, DOGGYCUM, PAIZURI_START/SLOW/FAST/CUM, PAYMENT,
   WAVE, WAVE_IDLE. Their logic lives almost entirely in `JennyEntity` (44 refs) and
   `JennyPlayerEntity` (43 refs) - NOT in shared code - so EllieEntity/ElliePlayerEntity need:
   - animationPredicate cases mapping each Action to `animation.ellie.<name>`
   - setCurrentAction / getNextAction / getCumAction chains
   - startActionFromHandState + doAction strings + interaction menu options
   - bed walking (`IBeddableSexGirl.goToSexBed`, zFlag, bedWalkTicks, snapInPending packet case)
   - player positioning offsets (tuned for Jenny's size; Ellie is taller, expect re-tuning)
   - per-character voice sounds and `jenny.dialogue.*` lang keys (15 lang files)
3. Skeleton differences: 249 of Jenny's 294 geo bones exist in Ellie's model. 11 bones that Jenny
   animations move do not exist on Ellie (boobL, boobR, dd, flower, bigSmile, smugSmile,
   wideSmugSmile, inner/outerLashL/R). They should be skipped silently; confirm in-game.
   Ellie's scenes use a `boyCam` bone for the camera, Jenny's do not, so camera behaviour differs.

## Decisions to make before Phase 2
- KEEP Jenny registered. Removing the Jenny entity/items makes existing worlds report
  "missing registry entries" and deletes her from saves.
- Which scenes first (suggested order: wave -> payment -> boobjob -> blowjob -> doggy/bed, because
  doggy needs the bed/snap-in logic).
- Whether Jenny keeps her own scenes or becomes a skin/alias of Ellie.
