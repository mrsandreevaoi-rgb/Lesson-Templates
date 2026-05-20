# English Lesson Templates

This repository contains 15 interactive HTML slide templates for English lessons.
All templates use **Reveal.js** and share a consistent purple/orange design system.

When asked to create a lesson exercise, read this file, pick the right template,
copy it, and replace every `{{PLACEHOLDER}}` with real content.

---

## How to create a lesson exercise

1. Choose the template that matches the exercise type (see catalogue below).
2. Read the template file to find every `{{PLACEHOLDER}}`.
3. Replace ALL placeholders with the actual lesson content.
4. Return the complete, ready-to-use HTML file.

Never leave any `{{PLACEHOLDER}}` unfilled in the output.

For `{{BUTTON_ID_*}}` placeholders: generate short unique IDs like `btn-1`, `btn-2`, etc.
For `{{IMAGE_URL_*}}` placeholders: use the image URL supplied by the teacher, or leave a clearly labelled placeholder URL such as `IMAGE_URL_GOES_HERE` if no image was provided.

---

## Template catalogue

### 1.1_1.html — Look and Say
**When to use:** Vocabulary presentation. Students look at images and say the words aloud.
**Layout:** 6 flip cards in a 3×2 grid. Front = image, back = word + audio button (Web Speech API, British English).
**Placeholders:**
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_6}` — unique IDs for each card
- `{{WORD_1}}` … `{{WORD_6}}` — word shown on the back of each card
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_6}}` — image shown on the front

---

### 4.1_1.html — Choose and Click
**When to use:** Students select one or more correct images from a set of three.
**Layout:** 3 image buttons side by side. Click toggles a green checkmark overlay.
**Placeholders:**
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_3}}`
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_3}}`

---

### 4.2_1.html — Click on the Card
**When to use:** Students see a question and click word cards to reveal matching images.
**Layout:** Question text at top, 3 flip cards below (front = word, back = image).
**Placeholders:**
- `{{QUESTION}}` — question text (e.g. "Click to see the pictures")
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_3}}`
- `{{WORD_1}}` … `{{WORD_3}}` — word on card front
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_3}}` — image on card back

---

### 7.3.html — Listen and Click the Correct Option
**When to use:** Listening comprehension. Students listen to audio and pick the right image.
**Layout:** YouTube player + "Listen" badge + "Click correct option" badge at top. Two large photo buttons below, each with a checkbox beneath it.
**Note:** Button 1 must be the CORRECT answer (`data-correct="true"` is already set). Button 2 is the distractor.
**Placeholders:**
- `{{YOUTUBE_ID}}` — YouTube video ID only (e.g. `dQw4w9WgXcQ`)
- `{{BUTTON_ID_1}}` — correct answer button ID
- `{{BUTTON_ID_2}}` — wrong answer button ID
- `{{IMAGE_URL_1}}` — image for correct option
- `{{IMAGE_URL_2}}` — image for wrong option

---

### 8.html — Listen and Click
**When to use:** Listening + recognition. Students listen and flip cards to reveal images.
**Layout:** YouTube player + badge at top. 6 orange flip cards in a 3×2 grid (front = orange, back = image).
**Note:** The YouTube URL in the template contains a placeholder video ID `XqZsoesa55w` — replace the entire `src` attribute value with the correct embed URL.
**Placeholders:**
- Replace `XqZsoesa55w` in the iframe src with the actual YouTube ID
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_6}}`
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_6}}`

---

### 11.2_2.html — Play a Game
**When to use:** Game-style activity. Students flip cards to discover hidden images.
**Layout:** 9 soft-purple flip cards in a 3×3 grid (front = blank purple, back = image).
**Placeholders:**
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_9}}`
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_9}}`

---

### 12.1.html — Look and Remember → Click the Missing Item
**When to use:** Memory exercise. Phase 1: students study 3 images. Phase 2: one image is hidden and students must pick it from 3 answer options.
**Layout:** Top row = 3 photo slots. Bottom row = 3 answer buttons (hidden until phase 2). Orange "What do you remember?" button switches phases.
**Placeholders:**
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_3}}` — the three study images (top row)
- `{{BUTTON_ID_1}}` — the CORRECT answer button (set `data-correct="true"` and `data-missing-slot` to `1`, `2`, or `3`)
- `{{BUTTON_ID_2}}`, `{{BUTTON_ID_3}}` — wrong answer buttons
- `{{MISSING_SLOT}}` — which slot number disappears in phase 2 (e.g. `2`)
- `{{IMAGE_URL_CORRECT}}` — image for the correct answer button (same as the missing slot's image)
- `{{IMAGE_URL_WRONG_1}}`, `{{IMAGE_URL_WRONG_2}}` — images for wrong answer buttons

---

### 13.3_2.html — Play the Memory Game
**When to use:** Classic memory matching. Students match photo cards with word cards.
**Layout:** 4×2 grid. Row 1: 4 orange photo cards. Row 2: 4 purple word cards. Cards are shuffled in pairs.
**Pair logic:** Each photo card has `data-pair="pair-X"` and each word card also has `data-pair="pair-X"` — matching pair letters must match.
**Placeholders:**
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_4}}` — pair IDs (used for both photo and word cards)
- `{{WORD_1}}` … `{{WORD_4}}` — words on word cards
- `{{IMAGE_URL_1}}` … `{{IMAGE_URL_4}}` — images on photo cards

---

### 17.1_1.html — Look, Guess and Say → Click the Correct Option
**When to use:** Speaking + comprehension check. Students look at an image, say their answer, then click to verify.
**Layout:** Large image on the left. Question + 4 labelled buttons (A/B/C/D) on the right. Buttons show green (correct) or red (incorrect) on click.
**Note:** Button 1 is CORRECT (`data-correct="true"` already set). Buttons 2–4 are wrong.
**Placeholders:**
- `{{IMAGE_URL}}` — main question image
- `{{QUESTION}}` — question text shown above the buttons
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_4}}`
- `{{CORRECT_ANSWER}}` — text for button A (correct)
- `{{WRONG_ANSWER_1}}` — text for button B
- `{{WRONG_ANSWER_2}}` — text for button C
- `{{WRONG_ANSWER_3}}` — text for button D

---

### 18.3_2.html — Look, Say and Match
**When to use:** Matching exercise. Students draw lines to connect images with words.
**Layout:** Row of 3 images (labelled a/b/c) above a row of 3 word buttons (labelled 1/2/3). SVG lines drawn on click.
**Pair logic:** Each image card has `data-pair="{{PAIR_X}}"`. Set `PAIR_A`, `PAIR_B`, `PAIR_C` to the IDs of the matching word buttons (`1`, `2`, or `3`).
**Placeholders:**
- `{{IMAGE_URL_A}}`, `{{IMAGE_URL_B}}`, `{{IMAGE_URL_C}}`
- `{{PAIR_A}}` — ID of the word that matches image A (e.g. `2`)
- `{{PAIR_B}}` — ID of the word that matches image B
- `{{PAIR_C}}` — ID of the word that matches image C
- `{{WORD_1}}`, `{{WORD_2}}`, `{{WORD_3}}`

---

### 20.1.html — Look, Find and Click
**When to use:** Picture comprehension. Students study a scene image then answer a question by clicking one of three text buttons.
**Layout:** Full-width scene image at top (~60%). Question text + 3 orange answer buttons below.
**Placeholders:**
- `{{IMAGE_URL}}` — scene image
- `{{QUESTION}}` — question text
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_3}}`
- `{{OPTION_1}}` … `{{OPTION_3}}` — button text labels
- `{{IS_CORRECT_1}}` … `{{IS_CORRECT_3}}` — `true` for the correct button, `false` for the others

---

### 30.2_1.html — Read and Click
**When to use:** Reading + image recognition. Students read a word and click the matching photo; the photo then fills a display frame.
**Layout:** Large word hint on the left + dashed answer frame on the right. Three photo buttons below.
**Note:** Button 1 is the CORRECT answer (`data-correct="true"` already set).
**Placeholders:**
- `{{WORD}}` — the word students read (e.g. `apple`)
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_3}}`
- `{{IMAGE_URL_1}}` — correct image (also shown in answer frame on correct click)
- `{{IMAGE_URL_2}}`, `{{IMAGE_URL_3}}` — wrong images

---

### 45.1.html — Click the Correct Option (Fill-in-the-Blank)
**When to use:** Gap-fill exercise with image context. Students click buttons to fill blanks in sentences.
**Layout:** Left column: image + text block with 1–2 blank slots. Right column: 4 orange answer buttons.
**Logic:** 1 blank → 1 correct + 3 wrong buttons. 2 blanks → 2 correct + 2 wrong. Set `data-correct="true"` and `data-blank="blank-N"` on correct buttons.
**Placeholders:**
- `{{IMAGE_URL}}` — context image
- `{{TEXT_BEFORE_BLANK_1}}`, `{{TEXT_AFTER_BLANK_1}}` — text around the first blank
- `{{TEXT_BEFORE_BLANK_2}}`, `{{TEXT_AFTER_BLANK_2}}` — text around the second blank (remove the second sentence div if not needed)
- `{{CORRECT_ANSWER_1}}`, `{{CORRECT_ANSWER_2}}` — `data-answer` values for blanks
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_4}}`
- `{{ANSWER_1}}`, `{{ANSWER_2}}`, `{{ANSWER_3}}` — text for correct buttons
- `{{WRONG_ANSWER}}` — text for the wrong button

---

### 46.1_1.html — Look, Guess and Say → Build a Phrase
**When to use:** Speaking + sentence construction. Students click words in the correct order to build a phrase; a character (Charlie) walks across a bridge as each word is placed.
**Layout:** Animated bridge scene with Charlie + phrase display box above. 5 shuffled word buttons below.
**Note:** Buttons are visually reordered by CSS `order` but DOM order defines the CORRECT word sequence. Keep DOM order = correct phrase order.
**Placeholders:**
- `{{BUTTON_ID_1}}` … `{{BUTTON_ID_5}}`
- `{{WORD_1}}` … `{{WORD_5}}` — words in CORRECT phrase order (DOM order)

---

### 75.html — Look, Read and Guess → Complete the Sentence
**When to use:** Reading + free writing. Students look at an image and type answers into blank fields.
**Layout:** Large scene image at top (shrinks to fit). 1–3 editable sentence blanks below (remove unneeded sentence rows from the HTML).
**Note:** No auto-check — teacher sees exactly what the student typed.
**Placeholders:**
- `{{IMAGE_URL}}` — scene image
- `{{TEXT_BEFORE_1}}`, `{{TEXT_AFTER_1}}` — text around blank 1
- `{{TEXT_BEFORE_2}}`, `{{TEXT_AFTER_2}}` — text around blank 2
- `{{TEXT_BEFORE_3}}`, `{{TEXT_AFTER_3}}` — text around blank 3

---

## Quick-pick guide

| Goal | Template |
|------|----------|
| Introduce new vocabulary with images | 1.1_1 |
| Select correct image(s) | 4.1_1 |
| Reveal image by clicking a word card | 4.2_1 |
| Listen to audio, pick correct image | 7.3 |
| Listen to audio, flip image cards | 8 |
| Free flip-card game (9 images) | 11.2_2 |
| Memory: what image is missing? | 12.1 |
| Classic memory matching (photo + word) | 13.3_2 |
| Image + 4-option multiple choice | 17.1_1 |
| Match images to words with lines | 18.3_2 |
| Scene image + 3-option question | 20.1 |
| Read a word, click matching photo | 30.2_1 |
| Fill blanks by clicking word buttons | 45.1 |
| Build a sentence in correct order | 46.1_1 |
| Free-write answers under an image | 75 |
