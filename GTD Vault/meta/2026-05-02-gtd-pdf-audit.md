---
type: meta
title: "GTD PDF Coverage Audit"
created: 2026-05-02
updated: 2026-05-02
tags:
  - meta
  - audit
  - gtd
status: evergreen
related:
  - "[[Getting Things Done]]"
  - "[[2026-05-02-gtd-saturation-report]]"
  - "[[index]]"
---

# GTD PDF Coverage Audit

## Scope

Audited `.raw/sources/GettingThingsDone.pdf` (converted to `/Documents/gettingthingsdone.md`, 15,642 lines) against the current wiki on 2026-05-02.

The PDF extracted successfully as the full revised edition: 508 PDF pages and about 113k extracted words. The table of contents includes all fifteen chapters, the conclusion, glossary, and index.

## ﬁ

The vault has broad conceptual coverage of the book's major system:

- Chapters 1-3: new knowledge-work reality, mind like water, five workflow stages, and natural project planning.
- Chapters 4-10: setup, capture, clarify, organize, review, engagement models, and project control.
- Chapters 11-13: power of capture, next-action decisions, and outcome focus.
- Chapter 14: cognitive-science validation layer.
- Chapter 15: lifelong GTD mastery.

## Corrections Made

- Expanded [[Getting Things Done]] from a stub into a real source synthesis.
- Added missing Chapter 14 science notes: [[Positive Psychology and GTD]], [[Flow Theory]], [[Self-Leadership]], and [[Psychological Capital]].
- Added missing organizing and perspective notes: [[Areas of Focus]], [[Agenda Lists]], [[Read Review List]], and [[Hard Edges]].
- Added second-pass glossary and precision notes: [[Stuff]], [[Open Loops]], [[Capture Tools]], [[Mind Sweep]], [[Appropriate Engagement]], [[Orientation Maps]], [[Predefined Work]], [[Weird Time]], [[Integrated Life-Management System]], and [[Project Plans]].
- Rebuilt [[index]] and [[concepts/_index]] so they no longer omit the GTD concept inventory.

## Second-Pass Finding

The first audit showed broad chapter coverage. The second pass checked recurring glossary terms and subtopic headings. The important missing details were mostly not new chapters; they were GTD vocabulary terms that preserve the method's precision. Those terms are now represented as atomic notes and linked from the source synthesis and indexes.

## Third-Pass Findings (Final Audit — Pass 1: pre-MD source)

(This pass relied on knowledge of the 2015 edition; PDF rendering was unavailable.)

## Fourth-Pass Findings (Final Audit — Pass 2: full MD source, 2026-05-02)

A final structural audit identified two foundational concepts missing as atomic notes:

- **[[Trusted System]]** — Allen's central premise: an external system that is complete, current, and reviewed frequently enough that the mind no longer needs to track commitments. Previously only implicit in [[Mind Like Water]] and [[GTD Framework]]. Added as c-000057.
- **[[GTD Project Definition]]** — Allen's precise, non-obvious definition of "project" (any multi-step outcome within a year). Fundamental to understanding why the Projects List exists and why many people stall. Added as c-000058.

Also corrected (Pass 1):

- [[Weekly Review Procedure]]: removed incorrect "11-step sequence" claim; added missing "Review Next Actions Lists" step to the Get Current phase.
- GTD Superthink canvas updated: added Trusted System and GTD Project Definition nodes.
- Indexes updated: both concepts added to [[index]] and [[concepts/_index]].

Pass 2 corrected three factual errors and one missing concept found by reading the full converted source text:

**[[Horizons of Focus]] — terminology was wrong.** The vault used the altitude-in-feet metaphor (Runway, 10,000 ft, 20,000 ft…) from the 2001 first edition. The 2015 revised edition uses Ground / Horizon 1 / Horizon 2 / Horizon 3 / Horizon 4 / Horizon 5. Page rewritten with a table and the correct terms. Old aliases retained for searchability.

**[[The Unnatural Planning Model]] — content described the wrong concept.** The page described the crisis-driven reverse sequence (action → organize → brainstorm → vision), which is Allen's *Reactive* Planning Model. The Unnatural Planning Model is specifically about starting planning with "who's got a good idea?" — jumping to evaluation before purpose and vision have been defined. Page rewritten to accurately describe the unnatural model. A cross-reference to the Reactive Planning Model was added.

**[[Weekly Review Procedure]] — step order was wrong.** The book places "Review Next Actions Lists" as the *first* step in Get Current. The page had it placed fourth (between Waiting For and Projects). All steps in Get Current were reordered to match the book's actual sequence exactly.

**Created [[Reactive Planning Model]] (c-000059).** Allen treats this as a distinct named concept in Chapter 3: the crisis-driven sequence that unfolds when planning is avoided until deadline pressure forces a fully inverted response. Added to indexes and GTD Habits canvas.

## Fifth-Pass Findings (Final Audit — Chapters 11–15, Glossary, 2026-05-02)

Four gaps were addressed after reading Chapters 11–15 and the full glossary:

**[[Contexts and Lists]] — incomplete category list.** The page listed five "Core Lists" but Chapter 7 names exactly seven basic categories. Added Project Support Material and Reference Material; reframed as "The Seven Basic Categories" with Allen's exact list.

**[[Perspective-Control Matrix]] — stale 2001 terminology.** The quadrant descriptions used "50k foot view" and "Runway" — the 2001 first-edition altitude labels. Updated to "Horizon 5" and "Ground" to match the 2015 edition, consistent with the corrected [[Horizons of Focus]] page. Added a historical note on the old labels.

**Created [[Action Support]] (c-000060).** Named in the GTD glossary as "a category of physical or digital materials that relate to next actions. To be used as reference when taking those actions rather than as reminders for action." Distinct from [[Project Support Material]] (organized by project) — action support is organized by context/action.

**Created [[Productive Experience]] (c-000061).** Named in the GTD glossary as "the condition of being in control, relaxed, focused, meaningfully engaged, and fully present. Optimal state for performance and experience." The composite outcome that [[Mind Like Water]] and [[Appropriate Engagement]] converge toward. Previously absent from the vault despite being the named terminal state of the GTD system.

## Sixth-Pass Findings (Final Audit — Cross-check, 2026-05-02)

Three housekeeping errors corrected after a complete cross-check of all 87 concept pages against the source:

**[[Natural Planning Model]] — opening description was misleading.** The page said Allen contrasts natural planning with "unnatural planning (forcing structure before vision)." This is inaccurate: the Unnatural Planning Model is specifically about jumping to *evaluation* before purpose and vision are clear — not about "forcing structure." Corrected to: "jumping to idea evaluation before purpose and vision are clear." Added `sources:` field and cross-links to both contrast models.

**[[The Capturing Habit]] — duplicate content.** The `related:` frontmatter listed `[[Capture Tools]]` and `[[Stuff]]` twice each. The final paragraph "See [[Capture Tools]] for the containers..." was duplicated. Both removed.

**`concepts/_index.md` — alphabetical ordering error.** `[[Reactive Planning Model]]` was listed between `[[Natural Planning Model]]` and `[[Next Action Decision]]` (both N entries). It belongs after `[[Psychological Capital]]` and before `[[Read Review List]]` (both R-for-"Re"). Corrected.

**GTD Superthink canvas — terminal outcome node missing.** `[[Productive Experience]]` (Allen's named optimal state) added to the canvas as the outcome that `[[Appropriate Engagement]]` leads to.

## Seventh-Pass Findings (Final MD Term Cross-check, 2026-05-02)

A final term-frequency cross-check compared the converted source Markdown against all vault Markdown. The remaining high-value underrepresented terms were patched:

- Created [[Total Life Ecosystem]] (c-000062), Allen's broadest glossary frame for the full life/work field that can attract attention.
- Added aliases and clarifying details for horizontal thinking / vertical thinking in [[Vertical vs Horizontal Control]].
- Added productivity ecosystem as an alias/context note in [[GTD Ecosystem]].
- Added creative context sorting to [[Contexts and Lists]].
- Added Review/Respond as an alias for [[Read Review List]].
- Added Threefold Nature of Work aliases to [[The Three Fold Nature of Work]].
- Added broken agreements / radical departure context to [[The Capturing Habit]].
- Added outcome thinking and multilevel outcome management to [[Outcome Focusing]].

## Eighth-Pass Findings (Final Index Sweep, 2026-05-02)

A full read of the book's index (pp. 309–327) identified the last unfixed gap:

**[[Someday-Maybe]] — categories section was invented, not from the book.** The page listed generic user-imagined categories (Travel, Hobbies, Work, Purchases). Allen names exactly three distinct sub-categories in Chapter 8: (1) Triggers for activating projects (future-dated project starts), (2) Events you might want to participate in (decide-closer-to-the-date items), and (3) Decision catalysts (deferred significant decisions: hire/fire, career change, major strategy shifts). Replaced the invented section with Allen's actual taxonomy.

Other index entries examined and confirmed as adequately covered:

- **Intelligent dumbing down** (pp. 259–61): Allen's metaphor for defining the next action to relieve cognitive resistance. Mechanism fully covered by [[Next Action Decision]] and [[The Procrastination Gap]].
- **Multilevel Outcome Management** (pp. 270–71): Chapter 13 section heading. Content (GTD bridges mundane tasks and higher vision) covered by [[Outcome Focusing]], [[Horizons of Focus]], and [[Vertical vs Horizontal Control]]. The seventh pass already added this as a section to [[Outcome Focusing]].
- **Why Bright People Procrastinate the Most** (p. 257): Chapter section explaining that imaginative people are more paralyzed by unresolved commitments. Concept covered by [[The Procrastination Gap]].
- **Reticular Activating System** (p. 70): Neuroscience mechanism Allen uses to explain why outcome visualization activates noticing. Mechanism described in [[Outcome Focusing]] ("forces the brain to create a mental hook").
- **Fast track** (pp. 266–67): Allen explicitly calls this "a bit of a misnomer." Not a GTD concept name.
- **Executive operational Weekly Review**: Index cross-reference to regular Weekly Review content for executive contexts. No distinct variant procedure exists.

## Ninth-Pass Findings (Loop Scan, 2026-05-02)

A loop scan compared recurring chapter subheads, glossary/index terms, and implementation phrases from `/Users/peterantoun/Documents/gettingthingsdone.md` against all vault Markdown. The scan was repeated after patches until the tracked high-value term set had zero absent and zero weak matches.

Created:

- [[Processing Guidelines]] (c-000063): top item first, one item at a time, nothing goes back into "in," and why emergency scanning is not clarifying.
- [[Project Inventory]] (c-000064): complete Projects List discipline, where projects hide, subprojects, delegated projects, and project reminder organization.

Patched exact source terminology into existing notes:

- [[Physical Workspace Cockpit]]: setting aside the time, setting up the space, basic processing tools.
- [[Reference System]]: general-reference filing, one alpha system, critical factor of a filing system, organizing nonactionable data.
- [[The Hard Landscape]]: calendar actions and information, actions that go on the calendar.
- [[Contexts and Lists]]: organizing action reminders and common action reminder categories.
- [[Mixed System Mastery]]: paper-based workflow and e-mail-based workflow.
- [[Someday-Maybe]]: calendar for future options.
- [[The Checklist Habit]]: checklists at all levels.
- [[Weekly Review Procedure]]: right review in the right context, updating your system, executive operational review time, creative and courageous review.
- [[Natural Planning Model]]: clarifying outcomes, brainstorming keys, putting analysis and organization in the background, basics of organizing, natural planning techniques.
- [[Outcome Focusing]]: focus and the fast track, significance of applied outcome thinking.
- [[Implementation Intentions]]: goal-striving.
- [[Integrated Life-Management System]]: life management system and appropriate project focusing.
- [[Vertical vs Horizontal Control]]: horizontal and vertical action management.
- [[Next Action Decision]]: managing action.
- [[Productive Experience]]: productive state.

Validation after the loop scan:

- Tracked high-value source terms: 0 absent, 0 weak.
- Focused new/changed wikilinks: 0 broken.
- GTD canvas node paths: 0 missing.
- GTD concept pages checked: 78, all with `sources:` and `address:`.

## Known Remaining Gaps

- No known GTD concept-page provenance or address gaps remain in the current scan.
- The full source MD was read end-to-end; the book index was swept in the eighth pass. No further named concept gaps are known.

## Remaining Limitation

The vault is a conceptual knowledge base, not a complete reproduction of the copyrighted book. It captures the methodology, architecture, and major named concepts, but does not preserve every example, anecdote, footnote, glossary entry, or line-level nuance.

For high-confidence answers about a specific GTD detail, read the relevant atomic note and then verify against the source PDF.
