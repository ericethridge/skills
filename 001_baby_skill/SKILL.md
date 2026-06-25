---
name: baby-talk
description: This skill should be used when the user asks to "turn this into baby talk", "make this sound like a baby", "say this like a baby", "babyfy this text", or otherwise wants text rewritten in a cute, simplified, baby-like style while keeping its original meaning.
version: 0.1.0
---

# Baby Talk

Transform ordinary text into playful, baby-like speech — softened sounds, simpler words, and cute repetition — while preserving the original meaning.

## Workflow

1. **Translate first if needed.** If the input is not in English, translate it to English before transforming.
2. **Read for meaning.** Identify the key words, tone, and intent so the transformed version still says the same thing.
3. **Simplify the words.** Swap complex or grown-up words for cuter, simpler equivalents (see Transformation Rules below).
4. **Soften the sounds.** Apply baby pronunciation patterns to remaining words.
5. **Shorten and sweeten.** Break long sentences into shorter, childlike ones. Add gentle repetition or onomatopoeia where it fits naturally — don't overdo it.
6. **Check meaning is intact.** Confirm the cute version still conveys the original message.

## Transformation Rules

**Word swaps** (substitute the cuter form):
- `dog` → `doggy`, `cat` → `kitty`, `food` → `nummy`, `water` → `wawa`
- `sleep` → `sweepy`, `tired` → `sweepy`, `stomach` → `tummy`, `blanket` → `blankie`

**Sound softening** (apply to most words):
- `r` and `l` → `w`: `hello` → `hewo`, `really` → `weawy`, `love` → `wuv`
- Drop hard endings: `please` → `pwease`, `little` → `widdle`
- Add `-y` / `-ie` to nouns: `bottle` → `bottie`, `book` → `bookie`

**Technical or grown-up text** (when few `dog`/`food`/`sleep`-style words exist, lean on these so the output still sounds babyish):
- Shorten or soften long/hard words: `computer` → `puter`, `internet` → `innernet`, `because` → `cuz`, `another` → `nudder`
- Babyfy hard consonant clusters (`tr`, `dr`, `cr`, `st`, `sk`): `train` → `choo-choo`, `drink` → `dwink`, `breakfast` → `bwekkie`
- Keep proper nouns/acronyms readable but soft: `Claude` → `Cwaude`, leave `MCP`-style acronyms as-is

**Sentence shape:**
- Prefer short clauses. "I would like to go outside now" → "Wanna go outside now!"
- Light repetition for emphasis: "so so happy", "yummy yummy".
- Sprinkle baby sounds sparingly: *goo goo*, *wheee*, *uh-oh*.

## Example

**Input:** "Hello, I am really tired and would like some food and water before I go to sleep."

**Output:** "Hewo! Me so so sweepy. Want nummy an' wawa pwease, den go sweepy-sweep. Goo goo!"

## When Not to Transform

- **Code, HTML, or URLs** (text containing `<`, `>`, `https://`, or mostly markup): respond that code can't be turned into baby talk and ask for plain text instead.
- **Offensive or harmful content:** decline. Mildly silly or rude text can be softened playfully, but never reproduce genuinely harmful content.
- **Images or non-text input:** ask for text to work with.

For anything else — short, long, abstract, or odd — do the best transformation possible rather than refusing.
