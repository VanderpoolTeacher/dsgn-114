# DSGN 114 — Introduction to Graphic Design

The student site. **Nothing in `docs/` is edited by hand.**

The source of truth is the course design folder:

```
_0 2026/DSGN Program/program-graphic-design/03_courses/DSGN-114/
  01_design/   glossary · rubrics · assessments · readings-and-viewings
  02_source/   week-01 … week-07 · assets
```

Change the markdown, then:

```bash
python3 build.py
```

`docs/` is regenerated and GitHub Pages serves it. Point it at another folder with `DSGN114_COURSE=/path/to/course`.

---

## What is published, and what is not

**Published** — `01-lesson` · `04-lab` · `05-assignment` · `student-files/*` · the ON SCREEN layer of `02-slides` · glossary · competency rubric · project brief · both project rubrics · the review list.

**Withheld** — `00-week-outline` · `03-demo` · `06-instructor-guide` · the SAY and WATCH FOR layers of every slide · course specification · course outline · assessment evidence · module plans · time on task · schedule · syllabus · the instructor guide for the project · the *Selecting the material* briefs in readings and viewings.

**Every link is resolved against the published set.** A link to a withheld file is unwrapped to plain text rather than left dangling, and tracking links are dropped — so nothing in `docs/` points at material students should not have.

Verified on this build: **44 pages · 247 internal links · 0 dead · 0 withheld files reachable.**

---

## Two things that bite

**`assets/` holds instructor sheets as well as images.** The typeface availability sheet, the revision instruction, the two prepared pitches, the presentation schedule. **Only image files are copied into `docs/`.** Everything students receive goes through `collect()`, where publishing is an explicit decision — never by being in a folder that gets copied.

*This was a real leak on DSGN 107's first build: an answer key and a walkthrough schedule both reached `docs/`. The guard is inherited here and was verified before the first push — 13 assets on disk, 6 images copied, 7 sheets withheld.*

**Screen copy is a blockquote. Unquoted text in an ON SCREEN block is a stage direction** and is dropped. Writing `> Blank.` publishes the word "Blank." to students; writing `Blank.` does not.

*Week 1 slide 6 is the live case — its ON SCREEN block is the unquoted line `Blank. A piece goes up and the room answers aloud.` Confirmed absent from `docs/week-01/slides.html`.*

---

## Assets

Specified in `02_source/course-assets.md`, 26 of them. A slide names its file in the `Selected` field:

```
| **Selected** | `assets/06-1-transfer-breaks.svg` |
```

An asset that does not exist yet resolves to a **"Shown in class."** placeholder rather than a broken image — so the deck names what is missing instead of faking it. **6 render; 5 are placeholders.**

**Five of the twenty-six are tagged `FIND` and can never be generated.** They are real published work the students read for a maker's decisions, and a generated image has no maker. See `course-assets.md` before making anything.

---

## Differences from `dsgn-107/build.py`

Eleven constants, no logic changes:

| | |
|---|---|
| `COURSE` · `COURSE_LONG` | `DSGN 114` · `Introduction to Graphic Design` |
| `DEFAULT_COURSE_DIR` · env override | `DSGN-114` · `DSGN114_COURSE` |
| `REFERENCE` | `the-commission-{student-brief,rubric,rubric-presentation}` |
| Third rubric slug | `presentation-rubric.html`, not `walkthrough-rubric.html` |

`NUMBER_WORD` already carried `7`. The week-count, phase-count and asset-tag handling are course-agnostic.
