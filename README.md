# Mandarin tone-audition — static review bundle

A single self-contained web page for a **qualified Mandarin speaker** to
audition five recordings and judge whether each is a good exemplar for teaching
lexical tone.

## Contents

```
index.html          the audition page (no build step, no framework)
.nojekyll           tells GitHub Pages to serve files verbatim
clips/*.wav         the five recordings (unmodified, CC BY-SA 4.0)
ATTRIBUTION.md      per-clip source, speaker, licence, SHA-256
README.md           this file
```

Nothing else is needed. There is **no server component**: opening `index.html`
in a browser is the whole experience. The page never sends data anywhere.

## How to use

1. Open `index.html` (double-click, or serve the folder with any static host).
2. Enter a short label/initials and a one-phrase competency statement
   ("native Mandarin speaker", "qualified Mandarin teacher", …).
3. For each clip A–E: play it, then choose **Result** (CLEAR / QUESTIONABLE /
   REJECT) and, separately, **Suitable for tone training** (YES / NO). Notes
   optional.
4. Click **Build summary**. Copy the generated plain text and send it back.

## What is being judged

For each clip, independently:

- **Identity** — is the intended Mandarin word actually spoken?
- **Tone** — is the expected lexical tone clearly and naturally realised?
- **Teaching suitability** — would you use *this exact recording* to show a
  learner what that tone sounds like?

You are **not** checking file formats, metadata, or Pinyin spelling — only the
sound.

## Licensing

The five clips are Lingua Libre / Wikimedia Commons recordings, **CC BY-SA 4.0**
(attribution + share-alike). See `ATTRIBUTION.md`. Review the share-alike
obligation before redistributing.
