# Muse shot generation playbook

## 1. Lock references and story state

Pick a canonical character still with a clear silhouette, stable proportions and identifying details. Pick a separate environment or prop reference when it needs to match adjacent shots. Use successful plates as references rather than frames from a take with identity drift. For Pip, the worked example uses the festival lantern plate for Pip and his wheeled companion, and the brass starter console plate for tower geography.

Track state per shot. Include who wears the scarf, who holds the battery, which boot is working, whether the chest panel is open, whether the cable is connected, and whose eyes are lit. Write the state before and after the action. Specify camera side and direction of travel. Do not rely on a long batch prompt to preserve state by itself.

## 2. Two-pass prompt template

**Plate**  
“Shot [ID]. Landscape [target], [framing]. Use [character reference] for design and [location reference] for layout. [Character A] is screen [left/right], [character B] is [position]. Show [starting prop and power state]. Keep [identity anchors] visible. Leave room for [action].”

**Motion**  
“Animate this approved plate. [One physical action] causes [one visible result]. Start [pose/state]. Show [contact and release]. End [result and reaction] and hold it. Camera [locked or one defined move]. Preserve [critical visual state]. Exclude [two or three known failure modes]. Return the actual video and report any deviation.”

Request a stable opening, action and readable end hold. Use timing ranges as direction rather than frame-accurate promises. A pilot might request an 8–10 second landscape take. Pip’s local takes were often measured at 1248×704, 24 fps and 10 seconds despite 2048×1152 landscape plates. These are historical observations. Verify each new file. Portrait source alone gave inconsistent framing in Pip tests.

## 3. Batch by continuity

Start with one representative contact test. Once it passes, batch compatible shots, typically three to six, with unique IDs and individual plate briefs. Inspect each plate before animation where the interface permits. Prefer small batches for difficult actions or if usage limits are close. Keep an explicit stop condition and use available credits only within the user's scope. On correction, change one identifiable cause at a time. Escalate to simpler coverage when the same issue repeats.

## 4. Direct and repair common failures

| Failure | Best next action |
|---|---|
| Robot becomes humanoid or proportions change | Return to the accepted full-body plate, simplify motion, specify scale and silhouette, and test one shot. |
| Hand misses or prop changes shape | Isolate one contact, give the prop a clear start/end owner, use a fixed camera, and use a close insert if needed. |
| Camera crops boots or antenna | Approve a wider plate with action margin, specify a fixed camera and trim any late reframe. |
| Rocket landing drifts | Separate flight and landing. Start close to the ground, define which boot fires, then show contact and the jet switching off. |
| Both faces darken at a sacrifice | Try a Pip-only shutdown insert, then cut to an already verified powered companion reaction. Avoid repeating the failed wide shot indefinitely. |
| Repair location or chest state changes | Correct the still first. Test dark start and powered finish independently. Use a face insert or reaction cut where the wardrobe or room does not match. |
| Cartridge becomes another object | Remove faces and hands from the insert. Keep the cartridge shape fixed and animate one indicator. Trim before global exposure collapse. |
| Aspect ratio drifts | Verify the source plate and actual video dimensions. Choose a clean crop only when faces, props and contact remain visible. Otherwise regenerate the plate or select another take. |

## 5. Ingest and review

Use the visible download control or supported media download operation. When using an in-app preview that has shown stale clips, verify the opened media matches its thumbnail before downloading. Do not guess asset IDs or use undocumented endpoints. Keep originals, make silent derivatives where the edit supplies audio, and probe the actual files. Check for duplicates if the UI reused an earlier preview.

Make a contact sheet for every take. Inspect first, action/contact and final frames. Check suspect moments at normal speed or across closely spaced frames. Verify silhouette, gaze, prop identity, contact, direction, camera and adjacent state. Classify each take `accepted`, `trim-only`, `provisional` or `rejected`. Record reason and usable in/out. Include actual duration, dimensions, fps and audio presence. A beautiful still does not establish that the motion works.

## 6. Worked prompt

**Pip lands carrying his friend.** Landscape medium-wide tower landing. Canonical compact Pip with teal shell, round antenna tip and mustard scarf. The smaller ivory robot is held securely against his chest. Start just above the floor with a short cyan jet from the left boot and the scuffed right boot dark. Pip descends slowly. Both boots touch the floor, his knees absorb the weight and the jet shuts off. End grounded with the friend still supported. Locked camera, feet visible, no jump after contact.

Review in order: identity → support/contact → boots planted → jet off → safe end pose. A kneeling end can work as an editorial choice if it reads as a safe landing. Select the clean interval and record that deviation.
