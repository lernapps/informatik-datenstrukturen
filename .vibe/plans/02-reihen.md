---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks. Never change a key or a value by hand.
# Archetype, as in the app's first plan. Allowed values: explainer, interactive, quiz.
archetype: explainer
# Current phase. Allowed values: explore, plan, code, commit.
phase: explore
# prePushFailures: failed pre-push runs of this increment, written by the hook.
prePushFailures: 0
# failedChecks: failed rules and runs, written by lernapps check and the hooks.
failedChecks: {}
---

# Increment: reihen

<!--
For you, the assistant. One increment of a published app: new competencies, chapters, pages, rounds, questions, or a
correction. The process is in AGENTS.md; this plan holds the method.
- `npx --no -- lernapps plan next` prints the task to do now, `plan done` ticks it and prints the next one.
- You write only below Goal, Key decisions, Notes, Answers, Content method and Retrospective, in the creator's
  language. Delete the comment of a section once the section is filled.
- The first version's decisions stand: archetype, content method, content guide. Never change an earlier plan.
- Work on the branch `increment/<NN>-<short name>`. Until Commit everything is local: push nothing.
-->

*Started 2026-11-30. Explore, Plan, Code, Commit.*

## Goal

Lernende der Klassen 9 und 10 speichern gleichartige Daten in einem Feld (Array) und greifen über den Index auf
einzelne Elemente zu: erst an einer Reihe nummerierter Schließfächer (unplugged), dann in der Programmierwerkstatt
(Welt „Feld“ in `coding`).

## Key decisions

- Neues Kapitel `reihen` nach `netze`, Klasse 9b (alle 14), Bild `klasse-9b.svg` aus informatik-datenbanken (Herkunft).
- Sammel-Wiederholung `recap: [informatik/variable, informatik/wiederholung-feste-anzahl]`: `variable` ist `requires` von
  `feld-array`; die Zählschleife braucht die Werkstatt (`for i in range(len(feld))`) (guess, beim Orchestrator gefragt).
- Kein neues Bauteil: Feld und Index mit Bildern, `generated` und Fragen; Programmieren nur in `coding` (Regel 3).
- app-templates ^0.33.0, tooling ^0.20.7 (Update zu Beginn).

## Notes

### Karte (gelesen 2026-11-30)

- `feld-array` „Feld (Array)“ 9-10, Strang daten, requires [variable], Lücke. iCan: „Ich kann gleichartige Daten in
  einem Feld (Array) speichern und über den Index auf einzelne Elemente zugreifen.“
- `variable` (algorithmen, 9-10, requires visuelle-programmierung, datentypen), von keiner App geübt.
- `wiederholung-feste-anzahl` „Zählschleife“ (algorithmen, 7-8), geübt von informatik-algorithmen und coding.

### Werkstatt `coding` (Commit 28d1673)

- Welt „Feld“: `feld-1` Fächer füllen (`feld[i] = i * 2`), `feld-2` Summe, `feld-3` Größtes, `feld-4` Tauschen
  (`merk`, `feld[len(feld) - 1]`). Ansicht Text (Python-Teilmenge), Index ab 0, verdeckte Tests mit anderen Längen.
- Links: `https://lernapps.net/coding/app/#feld-1`, englisch `https://lernapps.net/coding/en/app/#feld-1`.

### Didaktik

- Schließfächer im Flur der 9b, nummeriert ab 0 (Frau Berg: „wie im Computer“) → Feld, Element, Index, Länge.
  Fehlvorstellung „Zählen ab 1“: das letzte Fach hat den Index Länge − 1.
- Unplugged: Zettel in Schachteln/Fächern mit Nummer 0 bis 4, Aufträge „Lies Fach 3“, „Leg 7 in Fach 0“.
- Leitfrage der Galerie: Im Feld finde ich ein Element direkt über seinen Index (Hausnummer), ohne Weg; Galerie Stand 4.

### Umfang

- Drin: Feld als Reihe gleichartiger Werte, Element, Index ab 0, Länge, lesen `feld[i]`, schreiben `feld[i] = …`,
  Durchlaufen mit Zählschleife (Werkstatt). Nicht drin: zweidimensionale Felder, Listen mit wachsender Länge,
  Sortierverfahren (#495), Datentypen im Detail (#494).

## Explore

<!--
- All content questions belong here; Plan maps the answers onto the app. Ask; write no code.
- Skip what earlier answers or the app already tell. At most 2 questions per message, one topic each.
-->

### Tasks

- [ ] Read the README of the archetype's template (its path is in skill `lernapps-app`): what the app can do now.
      Tell the creator what is new, if it matters for this increment.
- [ ] Load the content guide `.agents/skills/app-content/SKILL.md` and read the earlier plans in `.vibe/plans/`: what
      the app teaches, how its content is made, what is open.
- [ ] Interview, one topic per question, the creator's words under "Answers": which competencies, chapters or rounds,
      for which school years; hurdles and examples; the amount; any change of look and feel or of terms. No answer:
      ask once more, then write your assumption with "(guess)".
- [ ] Load skill `lernapps-content-research`. Research what the content guide does not cover. Write under "Notes":
      the new competencies by chapter with their ids, the sources you opened.
- [ ] Write under "Notes" the didactic approach per competency and the scope (in, out, data range).
- [ ] The increment needs a kind of content the guide does not cover (a new page structure, screen, component or kind
      of exercise): load skills `lernapps-explainer-design` and `lernapps-exercise-patterns`. Else skip this task.
- [ ] **Checkpoint:** research. Show in plain words: the new competencies by chapter, the didactic approach, the
      scope, every "(guess)", the sources and what is unchecked. Stop and wait. Changes: change them, then ask again.

### Answers

Auftraggeber ist der Orchestrator (lernapps/apps#509), seine Worte vom 2026-11-30:

- Umfang: „Kap. 2 ‚Daten in einer Reihe: das Feld' (feld-array, 9-10), Klasse 9b (alle 14)“.
- Didaktik: „Reihe nummerierter Schließfächer (unplugged), dann in der Werkstatt ein Feld; der Index ist die Hausnummer
  des Elements.“
- Werkstatt: „`…/coding/app/#feld-1` (füllen), `#feld-2` (Summe), `#feld-3` (Größtes), `#feld-4` (Tauschen) … Index ab 0 –
  auf der Seite klar sagen, ggf. mit Fehlvorstellung ‚ab 1'.“
- Wiederholung: „per `recap`: variable/wiederholung aus #495 bzw. `coding`, was die Karte verlangt.“

## Plan

<!--
- Map the new content onto the app with the guide's patterns. The creator confirms the plan in one read.
- After the yes you work on your own.
-->

### Tasks

- [ ] Load skill `lernapps-content-growth`. Add the tasks of Code as slices, one per competency, in the guide's
      order, one call each: `npx --no -- lernapps plan add --at slices "<task>"`. Say in each which sub-agent may
      write it in parallel, if any.
- [ ] Write "Content method": the guide's patterns, figures and components per slice. Anything new: map it as skill
      `lernapps-explainer-design` says, and say why the guide's patterns do not fit.
- [ ] Draw a sketch of each new component or interactive exercise, in `.vibe/sketches/`.
- [ ] Show the creator, short: goal, new competencies by chapter, slices; in plain words what learners see and do and
      what is new. At most 2 questions.
- [ ] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.

### Content method

<!-- One line each: the guide's patterns, figures and components used, and where; anything new, what it does and
cannot. Something new goes into the guide in the slice that adds it. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build locally on the branch, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
- What you cannot decide: choose, write it under "Key decisions" with "(guess)", go on.
- The creator asks for a change: say your reading in one sentence first.
-->

### Tasks

- [ ] `git switch -c increment/<NN>-<short name>` from `main`. Commit this plan on it.
- [ ] Load skill `lernapps-cli`. Update the app as its section "Update" says. Commit the update alone and fix its
      findings before any content. The update replaces the `lernapps-*` skills: read again those you use.
- [ ] Load skill `lernapps-explainer` and the content guide.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool:
      `.agents/skills/lernapps-explainer/references/blocks.md` and
      `.agents/skills/lernapps-explainer/references/exercises.md`. A foreign language: also
      `references/language-tasks.md` in the same folder. A component in the plan: also `references/components.md`.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
<!-- tasks: slices: one per competency, as written in Plan -->
- [ ] **Checkpoint:** the pattern page, after the first slice. A slice in a pattern the app already has: show it to
      the creator and go on. A new pattern: load skill `lernapps-learner-check`, do its learner check, fix what it
      finds, then ask the creator whether the others may follow it, and wait.
- [ ] Update the content guide so that it describes the app as it is now (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every changed screen, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.

## Commit

<!--
- Publish with the creator's yes. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
-->

### Tasks

- [ ] If pages or exercises changed, load skill `lernapps-explainer-self-assessment` and update the self-assessment
      as it says. Commit.
- [ ] Load skill `lernapps-github`. Push the branch, open the preview pull request and see its checks to green, as it
      says.
- [ ] **Checkpoint:** publish. Show what the increment adds and the preview link. Ask whether it may go online. Stop
      and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says: the pull request squash-merged into
      `main`, the run of `Pages` watched to its end.
- [ ] Open the address the job `deploy` printed and confirm the new content. Never use a derived address.
- [ ] The app is listed and its entry changes (school years, summary): load skill `lernapps-listing` and write the
      changed entry. Else skip this task.
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it. A push of only `.vibe/` publishes nothing.
- [ ] The entry changed: open the pull request to the catalog as skill `lernapps-listing` says, without asking first,
      and see it to "bestanden". Else skip this task: `npx --no -- lernapps plan skip "entry unchanged"`.
- [ ] **Checkpoint:** list. Tell the creator the result: the pull request and its result, or, when the entry did not
      change, that the catalog takes over the app by itself. Tick it with their reply.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

## Retrospective

<!-- At the end of Commit. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, content guide, messages or answers, and your choice. "None" if none. -->
