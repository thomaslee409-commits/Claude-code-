# Simple English Mindset Mobile Cards

## 1. Learner profile & rules
- **Learner**: Jensen (strong foundation; goal is a native-born American mindset, natural register, fast connected speech, and cultural subtext, not textbook English).
- **Cultural focus**: everyday life, campus/workplace/youth culture across **California, New England, Florida, and Texas**. Strictly **no politics**.
- **Native correction protocol**: whenever Jensen replies in English in the terminal, immediately flag and rewrite any phrasing a native American wouldn't naturally say (even if grammatically correct), explaining the mindset difference in 1–2 crisp sentences.

## 2. Format: ultra-simple, mobile-first, single HTML file
- **Zero frameworks, zero build tools, zero backend, zero external requests** (no web fonts, no CDNs). Every lesson is **one standalone `.html` file** (inline CSS + minimal vanilla JS) saved as `lessons/NN_phrase_slug.html`, plus `index.html` at the root linking all lessons.
- **Mobile-first**: optimized for iPhone Safari. Max-width 430px centered, large readable fonts, generous whitespace, high-contrast color coding, smooth tap interactions; never flashy or cluttered.
- **Tap-to-listen**: browser-native Web Speech API (`en-US` voice) with **Slow (0.8×) / Native (1.05×)** buttons. No audio files.

## 3. Every lesson = exactly 4 cards
1. **Card 1: The Mental Picture (核心思维画面)**: phrase title + one minimalist inline SVG (max 5–6 elements) of the literal physical/spatial image native speakers feel + one short sentence on the core mindset.
2. **Card 2: Mindset Flip (中式直译 vs. 美式思维)**: tap-to-toggle card, **stiff/textbook** → **native**, showing what changed and *why* in one punchy line.
3. **Card 3: Fast Speech & Real Micro-Dialogue (连读 + 潜台词)**: how it sounds fast (linking, dropped sounds, bold stress) with listen buttons; a 2–3 line dialogue with a CA / New England / FL / TX vibe and a **"Tap to reveal subtext"** toggle.
4. **Card 4: When to Use & Your Turn (语域边界 + 1 句实战)**: 3-level badge bar (`Casual friend` / `Coworker` / `Formal boss`), one casual sibling and one formal sibling, and a one-sentence real-life scenario for Jensen to answer in the terminal.

## 4. Anti-repetition
`lessons_history.json` lists every phrase covered (including pre-seeded ones). Check both `phrase` and `aliases` before choosing; never repeat. Rotate regions across lessons so all four get used.

## Workflow: adding a lesson
1. Pick a phrase not in `lessons_history.json`.
2. Copy the newest file in `lessons/` as the template. Keep its CSS variables, card markup, `.listen` blocks and `<script>` unchanged; only swap content and the Card 1 SVG.
   - Listen block: `<div class="listen" data-say="Line one.|Line two." data-voices="1|0">` with the two `.play` buttons (`data-rate="0.8"` / `"1.05"`). `|` splits lines; `data-voices` picks voice 0 or 1 per line (alternate for dialogues).
   - Use straight apostrophes inside `data-say`; curly ones in visible text.
   - Color code: cobalt = native, tomato = textbook/stiff, amber = careful/subtext.
3. Name it `lessons/NN_slug.html` (next two-digit number).
4. Add an `<li>` to the lesson list in `index.html` (number order).
5. Append an entry to `lessons_history.json` (phrase, meaning, aliases, siblings, regions, lesson path, date).
6. Republish the claude.ai artifact (see below), then commit and push.

## Phone link (claude.ai artifact)
The site is also published as a private claude.ai artifact so Jensen can open it on his iPhone.
Republish with `publish_files` (patch mode) to the same slug, sending `index.html` plus the new lesson file at their repo paths.
- Artifact slug: `4c8c1be5-09de-482e-b508-429f1dfa29dd` (private to its owner; get the live version with `get_artifact` before republishing).
