# GitHub Bot Reference Pack (Dec 2026): Ranked Plan

People-facing summary for Carlos, kept as markdown so bots can read it too. Built Dec 6, 2026.
Nothing in this pack is on GitHub yet. No bot was changed.

## What is in the pack

| File | What it holds | Source | License |
|---|---|---|---|
| REF-01, REF-02, REF-03 | Every ACS code (1,195) with its element text, General, Airframe, Powerplant | FAA-S-ACS-1 (Nov 1, 2021, effective Sep 21, 2022) | Public domain |
| REF-04 | Results of checking the codes flagged unverified, and two citation errors found | ACS and eCFR | Public domain facts, TSTC write-up offered as CC0 |
| REF-05 | 14 CFR section numbers and titles for Parts 1, 21, 39, 43, 65, 91 and 147, with Reserved sections flagged | eCFR as of Dec 1 and Nov 13, 2026 | Public domain |
| REF-06 | FAA handbook and AC index with editions, status and chapter titles | FAA pages, handbook and AC tables of contents | Public domain |
| REF-07 | One shared set of accuracy and citation rules for every bot | Written for TSTC | CC0 |
| REF-08 | Exact versions and integrity hashes for chart, math, diagram, icon, caption and video player libraries | npm packages | Each library's own license, listed |
| MED-01 | Image prompt cards (7) and a house style for every picture | Written for TSTC | CC0 |
| MED-02 | Caption file rules, narration rules, pronunciation list (draft) and storyboard layout | Written for TSTC | CC0 |
| acs-codes.json, cfr-index.json | The same data in a form code can read | As above | Public domain |

Nothing here holds student, staff or private TSTC information.

## Ranked plan

1. Shared accuracy rules plus ACS code lists, for every tutor and QA bot. Highest gain. All four codes flagged unverified turned out to be real, so the lists let a bot check a code instead of guessing. Bots: GeneralTutor, AirframeTutor, PowerplantTutor, OralExamCoach, ShopMathCoach, LogbookCoach, TestQuestion, APStudyPlanner, PracticeDemoBot, FAAQA, CBTContentQA, FAASourceLibrarian. Files: REF-07, REF-01 to REF-04.
2. 14 CFR section index, for every bot that cites rules. Stops dead citations such as 14 CFR 43.12, which is Reserved. Bots: RegsFinder, FAAQA, FAASourceLibrarian, LogbookCoach, LessonPlanner7, PracticalProject, ShopBrief, CBTLabWriter, CBTLabWriterGeneral, LabSheetWriter, LabFormatter. File: REF-05.
3. Handbook and AC index, for every content and lab bot. Stops stale editions: AC 43.13-2C (7/29/26) replaced 43.13-2B, and older 2B copies are still in Drive. It also fills the gap that FAA-H-8083-1B and 8083-9B are on no bot. A web address costs no knowledge-file slot, which matters for AirframeCBT and PowerplantCBT (both at 30 of 30). Bots: all builder, lab and tutor bots, plus CBTDirector. File: REF-06.
4. Image prompt cards and house style, for picture bots. Same look across a lesson, no faces or logos, short label lists the image models can spell, and the "Illustration, not maintenance data" label every time. Bots: ImagePrompter, CBTCodeArt, CBTTypeAndLayout, CBTStoryboard, CBTImageCheck, CBTAnimatedArt, CBTChartArt. File: MED-01.
5. Caption, narration and storyboard templates, for video bots. One caption format all bots follow, and room freed in VideoLessonBuilder (49,163 of 50,000 characters) by moving its long recipes to a hosted file. Bots: VideoLessonBuilder, NarrationWriter, CBTStoryboard, AccessibilityQA. File: MED-02.
6. Library pins with integrity hashes, for page builders. Every CBT loads the exact same chart, math, icon and caption code. Bots: GeneralCBT, AirframeCBT, PowerplantCBT, CBTCodeArt, CBTChartArt, CBTDiagram, VideoLessonBuilder, CBTFunctionalQA, CBTCodeArtQA, CBTLibraryCoach. File: REF-08.

Left to the 3D bot work already under way: PartRenderer, InteractiveRenderingArchitect, MaterialsDirector, MechanicsAnimator, RenderQA and the 3D side of CBTDirector, Renderbot, RealismCoach and CBT3DLibrarian. Their assets and pins live in the tstc-amt-3d-assets repo and the TJS files.

## Asset storage ideas (not built yet)
- Approved pictures: a GitHub folder of finished illustrations, each with its prompt card, image model and date beside it, so bots can reuse a picture instead of making a new one. Only after Carlos approves each picture.
- Videos: GitHub Releases hold files up to 2 GB each; normal repo files stop at 100 MB and jsDelivr at 20 MB. Only videos with no faces, student voices or student work.
- A TSTC schematic symbol sheet (CC0), drawn in code, for wiring and system diagrams. No clean free aviation symbol set was found.

## How a bot would use a hosted file (after Carlos says yes)
Add one line to the bot's instructions with the file's full raw.githubusercontent.com address pinned to a commit, and the rule: read this file before citing an ACS code (or rule, or handbook). BoodleBox bots on Claude 5.5 Sonnet can read public addresses live. The files have no code blocks because BoodleBox's reader drops them.

## Open checks before rollout
- Test one bot reading one hosted file in BoodleBox preview.
- Test one library pin from REF-08 in a CBT page.
- An instructor checks the pronunciation list in MED-02 and tries three MED-01 cards.
- FAA-H-8083-30B chapter titles came from a textbook listing, not the FAA PDF.
