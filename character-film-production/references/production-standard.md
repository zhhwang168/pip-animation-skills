# Character film production standard

| Stage | Work | Gate and output |
|---|---|---|
| 1. Story | With ChatGPT, develop the opening question, causal beats and payoff. Use Stop, Stay, Feel, Finish and Send as audience checks. | One story spine and spoken-language choice. Define what the viewer should understand at the end. |
| 2. Storyboard | With Codex, map each beat to cue → visible action → result → reaction. Choose reusable gestures and bespoke story actions. Budget both motion and deliberate stillness. | Shot list with start/end, story purpose, start/end states, character references, key prop, camera, voice cue and fallback. |
| 3. Visual tests | Pick canonical character and setting references. Test a hard action such as handoff or landing, then inspect the action and its consequence. | Accepted test and repeatable prompt. For Muse use the companion skill. |
| 4. Footage | Generate in small batches and review each result locally. Trim or reframe usable sections, and prioritize missing causal events before cosmetic issues. | Originals, silent selects, contact sheets, measured metadata and a shot ledger. |
| 5. Audio | Record narration and dialogue separately where practical. Align phrases to storyboard events. Prepare music as separate cues with sparse arrangements under speech and intentional quiet at major emotional beats. | Source recordings, timed voice and music stems, optional review mix. |
| 6. Edit | Place accepted selects first. Use stills or holds where they serve the beat or where coverage is pending. Mark the difference in the ledger. Use purposeful cuts. Apply camera moves over holds only when they improve the read and suit the approved style. | Editable timeline and versioned review MP4. |
| 7. Deliver | Review the joins, action contacts, text bounds, audio entry points and end frame. Validate with the chosen renderer and decode the exported MP4 end to end. Verify runtime, resolution and audio streams. | Final MP4, project source, stems if requested, and a brief note on coverage or playback checks still unresolved. |

## Narration and music

Use clean, copy-ready narration with no spoken headings or recording instructions. Preserve originals. If ASR finds unwanted markers, confirm boundaries against silence or listen before cutting. When boundaries overlap speech, favor a replacement take over clipping a word. For Henry English, test doubled punctuation in a short recording before adopting it. Measure the result instead of assuming that a doubled comma or period produces a fixed duration.

Use the picture timeline as the shared clock. Preserve speech speed where practical. Maintain separate voice, music, and effects in the edit. Export aligned stems from zero with the same total duration. Use music authored by the user when supplied. Mureka can supply a light tutorial bed and separate story cues, such as friendship, rescue, sacrifice and recovery. Record actual source offsets, fades and any ducking.

## Combining a tutorial and a story

One useful order is tutorial → short production bridge → story. Explain ChatGPT planning, Codex coordination and editing, and Muse generation with real artifacts. Use the supplied screen recording for relevant excerpts, cropping unrelated windows and identifiers and checking the entire selected interval. Distinguish a recording of Codex or Mureka from illustrative storyboard art and rendered Muse footage. Keep the bridge readable without narration and record its voice against the approved picture.

## Working files

A useful structure is `storyboard/`, `footage/batch-XX/`, `voice/`, `music/`, `edit/`, `review/`, and `exports/`, adapted to the existing project. Separate files by purpose and preserve reviewed versions. Use stable shot IDs across storyboard, filenames and timeline. Keep working files local unless the user requests publication or another destination.

Record approval decisions in the edit notes. For example, the Pip film kept key held frames static after comparing a camera-move version. That preference applies to revisions of that film. A camera move on a held frame changes the framing. New generated acting is a separate coverage decision.
