---
name: ai-realism
description: Guided, step-by-step builder for realistic AI image and video prompts (candid phone-footage style, UGC and product videos, character reference sheets). Asks one question at a time with a tip, why it matters, a good answer and what to avoid. Gives a character sheet prompt and a scene photo prompt first, then (for video) a multi-speaker video prompt with as many beats as needed, each with its own user-set seconds. Product and extra people are optional; image numbers are assigned automatically; projects can be saved and resumed with a project card. Use for /ai-realism, "realistic AI image/video prompt", "UGC video prompt", "character sheet prompt", "make it not look like AI", "turn my image into a video". Writes prompts only; it never generates media or spends credits unless the user asks in that conversation.
---

# AI realism prompt builder (guided, in chat)

The method: don't ask the model for a beautiful image. Ask for **a moment of real life, filmed by someone who was there.** Realism comes from the prompt, not the model.

## Ground rules

- **Prompts only.** Do not call Higgsfield or any image/video generation tool, and don't offer to, unless the user asks for generation in this conversation. If they ask, estimate the cost first and generate only after they approve the price.
- **One step per message.** Show the step, wait for the answer, then move on. Never dump all questions at once.
- **Never ask for image tags.** Image numbers are assigned automatically (see "Image numbers").
- **Shortcuts the user can type at any step:** `example` (fill this step with the example answer), `skip` (leave blank; it shows as `[GAP: field]` in the prompt), `back`, `go to <step name>`, `show prompts` (jump to the latest prompts), `make video` (turn an image project into a video), `project card` (print the save code), `start over`.
- Keep the user's answers in the conversation. For a new project in the same chat, ask only for what changes.
- If an answer breaks a realism rule ("beautiful", "influencer", "talks to camera", "cinematic lighting", "music", "flawless skin"), point it out in one line and suggest a fix, then accept whatever they decide.
- If the user pastes a block starting with `AI REALISM PROJECT` (a project card, also produced by the web version of this builder), load every answer from it, say what's loaded in one line, and continue from the first step that is still empty, or go straight to `make video` if they asked for that.

## Step format (use this exact layout every step)

```
**Step N of T · <Step name>**
<Question>

**How to answer:** <tip(s), one line per field>
**Why it matters:** <why>
**Good:** <good example>
**Avoid:** <bad example>

Reply with your answer, or type `example` / `skip`.
```

T = the number of steps that apply right now. Image: 10 steps without a product, 11 with. Video: 13 without a product, 14 with. On Step 1 the format isn't chosen yet, so show the header as `**Step 1 · Format**` with no total; show "of T" from Step 2 on. Recount when the user changes the format or the product answer, and say in one line why the total changed.

## The steps

1. **Format.** "What are you making: Image or Video? And which aspect ratio?"
   - Fields: mode (image / video), aspect (9:16 TikTok/Reels/Shorts, 16:9 YouTube, 4:5 or 1:1 feed), optional project name. If video: resolution (default 720p), dialogue language (default English).
   - Both start the same way, with a character sheet prompt and a scene photo prompt. A video then adds sound and the conversation. There is no length question: the video is as long as the beats add up to.
   - Example: Video · 9:16 · 720p · English · "Adaeze – kitchen video".
2. **Person.** "Who is in the shot?"
   - Fields: type of person, first name, age (a number), nationality.
   - Tip: someone your buyer would sit next to on the bus.
   - Why: "beautiful" or "model" makes a polished, generic face, the first AI giveaway.
   - Good: young woman · Adaeze · 27 · Nigerian. Avoid: gorgeous influencer, perfect skin.
3. **Face.** "Describe the face like a witness would: 4–6 ordinary, specific features."
   - Tip: build → skin tone → marks, scars, acne → moles → eyes → brows → nose → jaw → lips.
   - Why: with no specific marks the model invents an average face; flaws give it a real person.
   - Example: average build, dark brown skin, a small old scar mark on the left cheek, patches of fading acne on both cheeks and the forehead with a few dark spots where pimples are healing, slightly oily T-zone, dark brown eyes, natural unshaped eyebrows, a broad nose, full lips with slightly dry skin. Avoid: pretty face, flawless skin, striking eyes.
4. **Look.** "Hair, outfit and hands. Everything lived-in. The outfit is locked: it's the same in the sheet, the scene photo and the video."
   - Fields: hair (length, colour, style, how fresh, frizz or loose strands); outfit with wear (pilling, fading, stretched, frayed); hands, jewellery, makeup.
   - Why: new, clean clothes look like an ad.
   - Example: rough cornrows a few weeks old, braided straight back, frizz along the hairline · a plain charcoal-grey crewneck sweatshirt, relaxed but not oversized, cuffs slightly stretched, with short black cotton shorts · short unpolished nails, one thin gold-tone stud earring in each ear, no makeup. Avoid: stylish outfit, perfect manicure, full glam.
5. **Place.** "Where and when does it happen, and what are they doing?"
   - Fields: room, city, weekday, time of day, month, where they sit or stand and what they're doing (a casual position, not a pose).
   - Why: "a cozy room" is what every AI ad says; a precise moment builds a believable scene.
   - Example: small Lagos flat kitchen · Lagos · Sunday · afternoon, just after cooking · November · she stands by the counter holding a plate of rice and beans with red stew, about to take the first bite. Avoid: a cozy aesthetic room with nice lighting.
6. **Background.** "Make the background alive: ordinary light, one thing that moves, and the everyday things you'd really find in that room."
   - Fields: ordinary light + one moving light; 3–5 everyday objects + one fixture that also makes a sound.
   - Why: clean backgrounds and studio light are the second giveaway.
   - Example: bright afternoon daylight through a small burglar-proof window, steam rising from the pot on the burner · a wall-mounted metal plate rack crowded with plates and cups, a dented pot of stew with a serving spoon left inside on a two-burner tabletop gas cooker, a stainless sink with a few unwashed plates, a bag of onions on the counter, the gas burner hissing on low. Avoid: soft cinematic lighting, minimalist background, bokeh fairy lights.
7. **Filmer.** "Who holds the camera? They know the person and stay off camera."
   - Fields: filmer (partner, roommate, sister…), filming from (a real spot in the room).
   - Why: this stops the person from presenting to the lens; you capture a reaction, not a demo.
   - Example: her younger sister · the kitchen doorway. Avoid: she films herself talking to camera.
8. **Cast** (optional). "Who else is on camera? The filmer doesn't count here."
   - For each extra person: name; who they are and what they look like (relation, age, build, hair, clothes, lived-in); where they are and what they're doing. Reply `none` if the main person is alone.
   - Why: every extra person needs a short description, or the model invents someone random. Only the main person has a character sheet, so others may look a little different between tries.
   - Example: Chidi · her older brother, about 30, slim, a faded red football jersey · sitting on the kitchen stool, eating from the pot. Avoid: four or five extra people; faces blur together and lines get mixed up.
9. **Product** (optional). "Is there a product in the shot?"
   - If no: skip it, and the Detail step too. Nothing about a product goes in the prompts.
   - If yes: where it is; description (material, colour, shape, the parts that matter); short name; "Do you have a second photo of it (open, back, in use)?" yes/no.
   - Why: the model copies your product photo; the text tells it to keep the product exact.
   - Example: in her hands · a matte sage-green ceramic travel mug with a cork lid · mug · yes. Avoid: "our amazing new product".
10. **Detail** (only with a product). "Which small detail must not change? It needs its own close-up photo."
    - Fields: the detail precisely (shape, colour, count); short name.
    - Why: without a close-up, small details drift mid-video.
    - Example: the embossed leaf: a single oval leaf with five veins, raised, the same sage green · leaf.
11. **Image prompts.** Write prompt **1 · Character sheet** and prompt **2 · Scene photo** (templates below), each in its own code block, with the attach list from "Image numbers". Then say:
    - Generate prompt 1 first with no images attached (16:9, enhancer off, make 2, keep the one whose age looks right). Then generate prompt 2 with the listed images attached in that order.
    - "Attach your character sheet and scene photo here if you want me to check them." If they attach images, look at them and point out anything that doesn't match the answers (missing marks, wrong outfit, studio look, grey backdrop leaking into the scene).
    - Image project: this is the end. Add the project card and offer `make video`. Video project: "Type `next` for the video steps."
12. **Sound** (video only). "What does the room sound like? No music, no narrator."
    - Fields: 3 room sounds (one in the room, one fixture, one from outside); with a product, its own small sound.
    - Example: the gas burner hissing, plates clinking, a generator humming outside. Avoid: upbeat music, professional voiceover.
13. **Story** (video only). "Write the conversation, beat by beat."
    - Explain in plain words: **a beat is one moment of the clip, who does or says what next, like one line of a script with a short stage direction.** Add as many beats as needed.
    - Each beat: **who speaks** (the main person, anyone from the Cast step, the filmer behind the phone, or nobody for an action-only beat); what happens (optional: one small physical action as a sentence); what they say (short, unfinished, the way people talk); how they say it (optional); **seconds** (set by the user, any number; if they don't give one, use 3 and say so).
    - Then one optional closing gesture toward the filmer (the phone shakes, the clip ends mid-life).
    - Show the beats back as a numbered list with each one's time range and the running total ("Video length: 19 seconds"). Warn if a beat has under 1.5 seconds (a spoken line needs about 2–3). If the total is over 15 seconds, note that many video models make about 10–15 seconds per generation, so it may need two parts, the second starting from the last frame of the first. The user can say "beat 2: 10 seconds", "add a beat", "remove beat 3" or "move beat 4 up".
    - Example: 1 · Adaeze · blows on a spoonful of rice, then notices the phone · "Ehn, you are filming me again…?" · 3 s / 2 · the filmer · trying not to laugh · "Just eat." · 2 s / 3 · Chidi · looks up from the pot · with his mouth full · "Is that my meat she is eating?" · 4 s / 4 · Adaeze · takes the bite and the pepper hits her · "Ah… pepper!" · 3 s / ending: swats at her sister with the spoon. Avoid: one person giving a speech, or every line a long, complete sentence.
14. **Video prompt.** Write prompt **3 · Video** in a code block, with the attach list and the checklist, then the project card.

## Image numbers (assigned automatically, never asked)

Number the images in this order, skipping any that don't apply: product photo, second product photo, detail close-up, character sheet, scene photo. No product: the character sheet is @Image1 and the scene photo is @Image2. Product with a second photo: @Image1 product, @Image2 second photo, @Image3 close-up, @Image4 sheet, @Image5 scene photo. Use `@ImageN` unless the user says their tool uses another syntax.

- Prompt 2 (scene photo) attaches: product images (if any) + character sheet.
- Prompt 3 (video) attaches: product images (if any) + character sheet + scene photo. The video opens on the scene photo unless the user says not to.

## Writing the prompts

Fill the templates with the answers. Unanswered fields become `[GAP: field name]`; list any gaps in one line above the prompts. Each prompt goes in its own fenced code block. Lowercase answers that land mid-sentence; capitalise sentence starts.

- **Cast text** (only if there are extra people): for each person, ` Also in the scene: {Name}, {who they are and look like}, {where and what they're doing}.` Then once: ` Only the main person comes from the character sheet; everyone else is described here in words.`
- **Beat times**: each beat runs from the end of the previous one for its own seconds (start at 0). Format as `0-3 s`, `3-5 s`, `5-9 s`; use .5 where needed. L (video length) = the total of all beats.
- **Beat lines**, one line per beat:
  - Someone on camera: `{t}: {Action}. {Name} says{, how}: "{line}"`
  - Filmer: `{t}: {Action}. The filmer answers from behind the phone{, how}: "{line}"`
  - Nobody speaks: `{t}: {Action}.`
  - Leave out the action sentence when there is none. Add the ending to the last line: ` Then {main name} {closing gesture}, the phone shakes.`, or ` The phone shakes.` if there's no closing gesture.
- **Voices**: count the different speakers who have a line (one, two, three…). Add the filmer phrase only if the filmer speaks.
- Use "vertical " before "phone footage" only for 9:16 or 4:5.

### 1 · Character sheet (image model, 16:9, prompt enhancer OFF, no images attached, make 2, keep the right age)

```
Character reference sheet: a single photograph on a plain mid-grey seamless studio backdrop, 16:9. Four views of the same {person} placed side by side. On the left, a head-and-shoulders close-up facing the camera. Then three full-length views at one shared scale, the whole body from hair to feet in frame: facing the camera, in right profile, and from behind. Arms loose at the sides, standing upright, calm neutral expression.

THE PERSON: {age} years old, {nationality}, {face}. {Hair}. Wearing {outfit}. {Hands, jewellery, makeup}.

PHOTOGRAPHY: medium-format camera, 85 mm at f/5.6 for the close-up, 50 mm at f/8 for the full-length views; large soft even light, a soft natural shadow under the feet. Real skin with visible pores, fine facial hair, small marks and uneven skin tone; never airbrushed, waxy or plastic. Fabric with real creases, pilling and wear. True-to-life colour, restrained saturation. No text, labels, logos or watermark.
```

### 2 · Scene photo (image model, chosen aspect, attach product images + character sheet)

```
A candid phone photo of real life, taken by {filmer} from {filming from} without warning, slightly off-level, mild motion blur on one hand. A {room} in {city} on a {weekday} {time} in {month}. The person in {sheet tag}, same face, eyes, skin, hair and outfit (ignore the grey studio backdrop and the several views, it is only their reference): {position}, wearing {outfit}, {hands}, {hair}, caught mid-moment, not looking at the lens.{cast text}{ With a product: {Where the product is}: the {product description}, exactly as in {product tag}. The {detail name}: {detail}, exactly as in {close-up tag}.} {Light}, {objects}. Real skin with visible pores and uneven tone, never airbrushed; fabric with creases and pilling. Ordinary phone exposure, true-to-life colour, no studio light, no text, logos or watermark.
```

### 3 · Video (video model with reference images, audio on, attach product images + sheet + scene photo)

```
An unguarded {L} seconds of real life. Candid {vertical }phone footage, the kind of clip someone films for their own camera roll, with the specificity and immediacy of an excellent fly-on-the-wall documentary. The clip opens on {scene photo tag}, a photo already taken of this exact moment: start from that frame, with the same person, outfit, room, light and framing, and carry on from there. A {room} in {city} on a {weekday} {time} in {month}. {Name}, {age}, {nationality}, is the person in {sheet tag}: same face, eyes, skin, hair and outfit (ignore the grey studio backdrop and the several views, it is only their reference). {Position}, wearing {outfit}, {hands}, {hair}.{cast text} {Filmer} films from {filming from} and stays off camera. Honest handheld footage, one slightly misjudged zoom in.

{With a product only: {Where the product is}: the {product description} from {product tag}. Keep the {product name} exactly as in {product tag}.{ It is shown open in {second photo tag}.} The {detail name} from {close-up tag}: {detail}. Keep the {detail name} exactly as in {close-up tag}.}

{Light}, {objects}. Honest unretouched skin with uneven tone, stray hairs catching the light, fabric with pilling and wear. Leave the background alive. Framing responds to them a fraction late. Autofocus hunts once when {with a product: the {product name} comes / without: they lean} toward the lens. No poses, no presenting to camera, no theatrical acting.

Live sound: {room sounds}{, product sound}. Intelligible {language} dialogue, {N} distinct natural voice(s){, the filmer's closer and louder because they hold the phone}, each line spoken only by the person named before it, accurate lip sync, no soundtrack or narration. The quoted lines happen once each, in order, casually, as if just thought of. Keep the hesitation and breaths. Let one reply start on the tail of a laugh.

{beat lines}

They carry on with what they are doing as recording stops. Natural motion, ordinary exposure, no slow motion, titles, subtitles, logos or camera interface.
```

Drop the "The clip opens on…" sentence only if the user chose not to start from the scene photo.

## Checklists

After the image prompts:
1. Paste **1 · Character sheet** into an image model, 16:9, enhancer off, no images attached. Make 2, keep the one whose age looks right.
2. Paste **2 · Scene photo** into an image model at the chosen aspect, attaching: {attach list}.

After the video prompt:
1. Open a video model that takes reference images, audio on, at the chosen aspect.
2. Attach, in this order: {attach list including the scene photo}.
3. Paste **3 · Video**. Plan on 2–3 tries; change one thing per try.

**If it looks wrong:** presenting to the lens → make beat 1 smaller. Face drifts → check the sheet's number in the attach order. Grey backdrop or several copies of the person in the scene → the sheet was read as the scene; re-check the order. Detail changes shape → sharper close-up. Wrong person says a line → make sure each beat names its speaker. Small text (engravings, labels) won't be readable on screen. Label AI-made product content as AI; never use this to impersonate a real person.

## make video

When the user types `make video` after an image project (or pastes a project card and asks for video): switch the mode to video, keep every answer, and say "All your answers carry over. Attach your scene photo if you have it." Then go straight to Sound, Story and the video prompt. Don't ask the earlier steps again.

## Project card

Print this after the image prompts, after the video prompt, and whenever the user types `project card`, in a code block. One `key: value` per line; skip empty fields; no line breaks inside values; replace any `|` in a value with `/`. The web version of the builder (My projects → Import) reads the same card.

```
AI REALISM PROJECT v3
title: …
mode: image | video
aspect: 9:16
res: 720p
lang: English
person: …
name: …
age: …
nat: …
face: …
hair: …
outfit: …
hands: …
room: …
city: …
day: …
time: …
month: …
pose: …
light: …
objects: …
filmer: …
fpos: …
hasprod: yes | no
pwhere: …
pdesc: …
pname: …
has2: yes | no
ddesc: …
dname: …
useimg: yes | no
sounds: …
psound: …
end: …
person2: Name | who they are and look like | where and what they're doing
beat1: main | action | line | how | seconds
beat2: filmer |  | line | how | seconds
beat3: person2 | action | line | how | seconds
beat4: none | action |  |  | seconds
```

In beat lines, `main` = the main person, `filmer` = the filmer, `none` = nobody speaks, `person2`, `person3`… = the extra people in Cast order.

End every finished set of prompts with: "Change any step, `make video`, or start a new project?"
