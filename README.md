# AP Human Geography — Unit 5: Agriculture and Rural Land-Use Patterns and Processes
### Interactive Study Webpage

Single-file interactive learning app for APHUG Unit 5, built as a DOK-gated progression (Webb's Depth of Knowledge 1 → 4) with AI grading via the Claude API. Part of the EdGeoInnovations APHUG series (Units 1–7 share the same engine).

## Run it
Static site — enable GitHub Pages (Settings → Pages → main branch root), or run `python3 -m http.server` locally. Opening index.html via file:// blocks media in some browsers.

## Structure
```
index.html   ← the entire app (HTML + CSS + JS)
audio/       ← 62 vocabulary term recordings (terms spoken; definitions on-screen)
videos/      ← the two featured unit videos (overview first, content deep-dive second)
```

## Stages
Videos → I · Toolkit (DOK 1: audio flashcards, Vocab Blitz, Farming System Lineup, sorting, Odd One Out) → II · Apply (DOK 2: Advise the Farm, Four-Quadrant Farm Classifier, Which Revolution Was That?, AI-graded short answers) → III · Analyze (DOK 3: FRQ 1 · The Isolated State, FRQ 2 · The Republic of Khetan, The Warping Rings) → IV · Extend (DOK 4: The Great Grain Debate, Draw Your Foodshed) → V · Boss Battle (20 MC + stimulus FRQ, report by learning objective).

## Claude API key
Paste an Anthropic API key in ⚙️ Settings (sessionStorage only, sent only to api.anthropic.com). Cold reader, warm explanations; revise-and-resubmit on missed points. Every activity has a non-AI fallback. **Never commit an API key.**

AP® is a registered trademark of the College Board, which was not involved in the production of this study tool.
