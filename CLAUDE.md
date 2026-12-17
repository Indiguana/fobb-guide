# FoBB Field Guide

Static study-guide site for CMU Foundations of Brain & Behavior. Plain HTML, no
build. Serve with `python3 -m http.server 4281`.

Own git repo: pushes to `main` publish to https://indiguana.github.io/fobb-guide/
via GitHub Pages.

When adding or revising a chapter from new lecture material, use the
`teaching-site` skill (it lives in the gamechanger repo at
`.claude/skills/teaching-site/`). Conventions:

- Pages write only `<main>`; `assets/site.js` injects the shell. Register every
  page in its `CHAPTERS` array, and add it to the lecture table in `index.html`.
- `<body data-page>` equals the filename; every `<h2>` has an `id`.
- Canvases need `style="width:100%;display:block"` (style.css doesn't size them).
- Colour words in captions must match the palette: `--accent` is orange,
  `--accent-2` teal, `--accent-3` violet, `--rose` pink, `--gold` gold.
- Don't put a bare `$` in prose — KaTeX treats it as a math delimiter.
- Verify every number in `python3` before writing it.
- Never write a caption describing results that no code produced.
- Mark reconstructed figures as reconstructions; flag where the slides and the
  study guides disagree.

Lecture numbering: the midterm study guide numbers the hearing lecture 12, while
its slide deck is titled "Lecture 13". The guide follows the study guide, since
that is what the exam is written against. Actual mapping:

| Lecture | Topic | Chapter |
| :-- | :-- | :-- |
| 10 | Vision IV — colour, V4, dorsal/ventral | `colour-pathways.html` |
| 11 | NeuroAI (guest: Dr. Maggie Henderson) | `neuroai.html` |
| 12 | Hearing & sound | `hearing-sound.html` |

For the final, `85-170_ Study Guide Finals.pdf` is the specification (cumulative,
Lectures 1–23). Its numbering runs one behind the slide file names from touch on:

| Final SG lecture | Slide file | Chapter |
| :-- | :-- | :-- |
| 13 Touch & proprioception | `L14_TouchProp` | `touch-proprioception.html` |
| 14–15 Action | `L14_Action_Part1`, `L16_Action_PartII` | `action.html`, `motor-system.html` |
| 16 & 22 Neuroplasticity | `L17_Neuroplasticity` | `neuroplasticity.html` |
| 17 Panel (not on exam) | `L18_Development_Talk` | — |
| 18 Attention | `L18_AttentionAwareness` | `attention.html` |
| 19 Cognitive control | `L19_CognitiveControl` | `cognitive-control.html` |
| 20 Consciousness | `L20_Consciousness` | `consciousness.html` |
| 21 Cravings | `L21_Cravings` | `cravings.html` |
| 23 Learning | none downloaded — built from SG questions, flagged | `learning.html` |

Older chapters carry an "Added for the final" section for SG questions the
midterm version missed. Mark anything not in the posted slides with
`<span class="pill">beyond posted slides</span>`.

Before finishing, run the skill's validator over this directory:

```sh
python3 <path-to-gamechanger>/.claude/skills/teaching-site/scripts/check_pages.py .
```
