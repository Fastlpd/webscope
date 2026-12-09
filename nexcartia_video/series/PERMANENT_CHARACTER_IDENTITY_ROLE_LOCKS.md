# NEXCARTIA — PERMANENT CHARACTER IDENTITY & ROLE LOCK SYSTEM
**Status:** Production standard proposed for creator approval  
**Applies to:** Every episode, teaser, still, poster, thumbnail, generated shot and promotional asset  
**Canonical source:** `nexcartia_video/series/NEXCARTIA_ROYAL_YEARS_BIBLE.md` and `nexcartia_video/series/CHARACTER_VISUAL_CANON.md`

## 1. Non-negotiable rule
A character is one continuing person, not a new design generated for each scene. Once the creator approves a canonical face and body reference, every later asset must preserve that identity. A prompt, model, provider, outfit, lighting setup or camera angle may not silently redesign the character.

**No candidate image becomes canon automatically.** The creator must explicitly approve the master reference. The first-generation image the creator prefers must be uploaded or otherwise supplied as an actual reference asset before it can be pinned here. Do not guess which image is meant from a thumbnail, text description or a prior generated preview.

## 2. Permanent identity asset structure
Store approved assets in the repository using stable character IDs. Never overwrite an approved master; new versions require creator approval and a dated/versioned filename.

```
nexcartia_video/
  assets/
    character_identity/
      REX/
        REX_MASTER_PORTRAIT_v001.png
        REX_FULL_BODY_FRONT_v001.png
        REX_FULL_BODY_3Q_v001.png
        REX_PROFILE_LEFT_v001.png
        REX_PROFILE_RIGHT_v001.png
        REX_EXPRESSIONS_v001.png
        REX_WARDROBE_PALACE_v001.png
        REX_WARDROBE_EXILE_v001.png
        REX_WARDROBE_REBUILDING_v001.png
        REX_IDENTITY_CARD.md
      MILO/
        MILO_MASTER_PORTRAIT_v001.png
        MILO_FULL_BODY_v001.png
        MILO_MARKINGS_DETAIL_v001.png
        MILO_AGE_STAGE_PUPPY_v001.png
        MILO_IDENTITY_CARD.md
      KING_EDRIC/
      QUEEN_ELARA/
      PRINCESS_AMARA/
      PRINCE_ADRIAN/
      CAPTAIN_TOMAS/
      PRINCESS_MELODY/
      SOPHIA/
      VICTORIA/
      JANE/
    locations/
    props/
```

Use the exact original file as the source. Avoid recompressing, cropping, recolouring or face-restoring the master. Cropped derivatives may be created for model input, but the original stays unchanged.

## 3. Identity card — required fields
Every character must have an identity card containing:
- Stable character ID and canonical full name.
- Canonical age for each story era; no accidental age drift.
- Approved master portrait path and approval status.
- Face anchors: face shape, eye shape/colour, nose, mouth, brows, distinctive marks, hairline and hairstyle.
- Complexion and undertone, recorded consistently under neutral lighting.
- Body anchors: height impression, build, shoulder/torso proportions, posture, gait and other stable visible traits.
- Voice: pitch range, rhythm, accent direction, vocal texture and speech habits.
- Movement: habitual gestures, stillness, walking rhythm, hand use and personal space.
- Role anchors: family ties, alliances, conflicts, secrets, knowledge boundaries and current emotional state.
- Wardrobe by era; wardrobe may change while identity does not.
- Approved reference image IDs and rejected variants with reason.
- Creator approval date and version.

Do not infer sensitive traits or add unapproved physical features. Keep descriptors grounded in the approved design.

## 4. Current canon anchors — do not embellish
These written anchors are provisional until the creator approves actual face/body images.

| ID | Role | Existing story/visual anchors |
|---|---|---|
| REX | Prince Rex Avelor; protagonist | 22 at exile; fair-to-light warm complexion; thick dark curls; dark expressive eyes; tall, lean athletic build; gentle but defined facial structure; observant, compassionate, practical, quietly funny, emotionally guarded under pressure. |
| MILO | Rex's dog | Very young puppy in palace opening; warm brown coat, small white chest marking, dark expressive eyes, simple collar; exact face, breed and proportions await approval. |
| KING_EDRIC | Rex's father, King | Late 50s; dignified weathered face; fair-to-light warm complexion; dark hair threaded with grey; controlled, authoritative, strategic; not a cartoon villain. |
| QUEEN_ELARA | Rex's mother, Queen | Early-to-mid 50s; graceful features, warm eyes, fair-to-light warm complexion, dark hair with subtle age changes; loving, cautious, conflicted. |
| PRINCESS_AMARA | Rex's younger sister | 19–20; fair-to-light warm complexion, dark expressive eyes, recognisable sibling resemblance to Rex but distinct face and styling; intelligent, direct, observant. |
| PRINCE_ADRIAN | Rex's cousin raised as brother | 23–24; fair-to-light warm complexion, dark hair, shared extended-family traits but distinct sharper face and controlled presentation; charming, disciplined, ambitious, insecure. |
| CAPTAIN_TOMAS | Palace guard | Middle-aged; respectful and visibly uncomfortable with the exile order; face and body await approval. |
| PRINCESS_MELODY | Later romantic lead | Independent protagonist introduced later; unique face, must not resemble Amara; appearance awaits approval. |
| SOPHIA | Melody's friend | Separate individual identity; visual and role reference awaits approval. |
| VICTORIA | Melody's friend | Separate individual identity; visual and role reference awaits approval. |
| JANE | Melody's friend | Separate individual identity; visual and role reference awaits approval. |

The story bible remains authoritative for personality, history, relationships, motivations, arcs and chronology. This table does not replace it.

## 5. Family resemblance without face duplication
- Rex is the primary family face anchor.
- Amara must read as his sister through selected shared family traits, but must remain unmistakably her own person.
- Adrian shares extended-family traits, not an identical face.
- Edric and Elara should plausibly contribute to the children's shared features.
- Melody, Sophia, Victoria and Jane must each have clearly distinct faces.
- Never solve continuity by cloning Rex's face onto another character.

## 6. Reference conditioning protocol for every image/video prompt
Every character-containing prompt must include:
1. Character ID(s) and exact scene/shot ID.
2. Approved master portrait and body reference asset(s) attached as references to the generation tool.
3. Age and story-era state for this scene.
4. Identity anchors to preserve.
5. Wardrobe and permitted temporary styling.
6. Expression and action required by the screenplay.
7. Location, time, weather, lighting, lens/framing and aspect ratio.
8. Continuity state entering the shot: props held, injuries if any, wet/dry hair/clothing, position, emotional beat and who knows what.
9. Explicit negative constraints: do not change face, complexion, eye colour, hair texture, age, body proportions, markings, or character identity; do not merge identities; no extra characters unless scripted.

A text prompt alone is not sufficient for identity-critical shots. Use image-reference conditioning or a character-reference feature when the provider supports it. If a provider cannot accept reference images, flag the shot as continuity-risk and do not represent it as a locked-identity result.

## 7. Character-to-script role lock
Before generating any shot, resolve its scene against the screenplay:
- Who is physically present?
- What is each character's role in this scene?
- What does each character know at this exact point in the timeline?
- What does each character want?
- What are they hiding?
- What is the emotional beat at the beginning and end of the shot?
- What physical actions and dialogue are actually scripted?
- Which relationships and boundaries must be preserved?

Do not invent dialogue, romantic chemistry, knowledge, props, backstory or actions that contradict the script. A character cannot react to a secret they have not discovered. Do not introduce future characters early for visual variety.

## 8. Continuity ledger
Maintain a per-episode, per-scene ledger with:
- Scene and shot ID.
- Character IDs present.
- Reference asset version used.
- Story date/time and character age.
- Wardrobe ID and accessory state.
- Hair, makeup, weather and dirt/wetness state.
- Props and which hand holds each prop.
- Screen direction, eyeline and position.
- Emotional state and action continuity.
- Dialogue line or silent performance cue.
- Generation provider/model and reference-conditioning settings.
- Review result: pass / revise / reject, with reason.

A rejected face must not be used as a reference for later shots. Never let a generated mistake become the new identity source.

## 9. Review gate before a shot enters the edit
Review at 100% crop against the approved master:
- Face shape and facial feature spacing.
- Eye shape/colour, nose, mouth, brows and hairline.
- Complexion/undertone under comparable neutral lighting.
- Hair texture and distinctive marks.
- Body silhouette, proportions and posture.
- Age appearance and Milo's growth stage.
- Wardrobe and prop continuity.
- Role, expression and action fidelity to the script.

Status meanings:
- **PASS:** identity and story continuity match; eligible for edit.
- **REVISE:** minor fix possible using approved reference; not eligible yet.
- **REJECT:** identity drift, role mismatch, timeline contradiction or severe artifact; never use.

Do not rely on the model's own claim that a face is consistent. Human visual approval is required.

## 10. Episode 001 lock
For `The Heir Who Was Sent Away`:
- Rex is 22 and must use one approved young-adult identity across palace, exile and room scenes.
- Rex's clothing changes by story circumstance; his face, complexion, hair, body and voice do not.
- Milo remains a very young puppy throughout this episode. Preserve warm brown coat, small white chest marking and the approved collar/markings.
- King Edric, Queen Elara and Captain Tomas must remain the same individuals in every appearance.
- Amara may be referenced by dialogue or evidence but must not be inserted into a scene unless the script calls for her.
- Melody, Sophia, Victoria and Jane do not appear in this episode.
- No store, product, logo or business activity appears. Nexcartia is not founded yet.
- The watcher remains unidentified; do not generate a recognisable face for the watcher.

## 11. Creator approval workflow
1. Creator supplies or identifies the preferred first-generation reference image for each character.
2. Build neutral face portrait and full-body reference from that chosen identity, preserving the original appearance.
3. Creator reviews a contact sheet of candidate angles and expression views.
4. Creator explicitly approves the canonical face/body package.
5. Save approved originals in the permanent asset folder and update identity cards.
6. Every new scene prompt references the approved files and its script scene ID.
7. Creator reviews continuity contact sheets before expensive video generation.
8. Any proposed identity redesign requires explicit creator approval and a new version; old approved references remain archived.

## 12. Production honesty
A written identity system does not itself make a video model remember a face. Persistence comes from storing approved reference images, attaching them to every generation, using provider-specific character-reference controls where available, and checking the results. Never claim face recognition or identity lock is active until actual reference assets and a tested generation workflow are in place.
