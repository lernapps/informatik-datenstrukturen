---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks. Never change a key or a value by hand.
# Archetype, as in the app's first plan. Allowed values: explainer, interactive, quiz.
archetype: explainer
# Current phase. Allowed values: explore, plan, code, commit.
phase: commit
# prePushFailures: failed pre-push runs of this increment, written by the hook.
prePushFailures: 0
# failedChecks: failed rules and runs, written by lernapps check and the hooks.
failedChecks: { explainer-readable-without-js: 1 }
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
  `feld-array`; jede Werkstatt-Aufgabe läuft mit einer Zählschleife (Orchestrator: ja). `variable` verlinkt auf
  `coding` `#variable-1`, bis #495 Kap. 5 live ist.
- Zwei Seiten für `feld-array`: `feld` und `werkstatt`, jede mit eigener Pflichtübung (Orchestrator: ja).
  `for i in range(len(feld))` wird vor dem Link in die Werkstatt erklärt.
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

- [x] Read the README of the archetype's template (its path is in skill `lernapps-app`): what the app can do now.
      Tell the creator what is new, if it matters for this increment.
- [x] Load the content guide `.agents/skills/app-content/SKILL.md` and read the earlier plans in `.vibe/plans/`: what
      the app teaches, how its content is made, what is open.
- [x] Interview, one topic per question, the creator's words under "Answers": which competencies, chapters or rounds,
      for which school years; hurdles and examples; the amount; any change of look and feel or of terms. No answer:
      ask once more, then write your assumption with "(guess)".
- [x] Load skill `lernapps-content-research`. Research what the content guide does not cover. Write under "Notes":
      the new competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" the didactic approach per competency and the scope (in, out, data range).
- [x] The increment needs a kind of content the guide does not cover (a new page structure, screen, component or kind
      of exercise): load skills `lernapps-explainer-design` and `lernapps-exercise-patterns`. Else skip this task.
- [x] **Checkpoint:** research. Show in plain words: the new competencies by chapter, the didactic approach, the
      scope, every "(guess)", the sources and what is unchecked. Stop and wait. Changes: change them, then ask again.
      Creator: Gut, weiter zum Plan. Ja, wiederholung-feste-anzahl in die Sammel-Wiederholung; variable auf coding (#variable-1) verlinken. Ja, zwei Seiten (feld + werkstatt), jede mit eigener Pflichtübung. for i in range(len(feld)) vor dem Link erklären.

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

- [x] Load skill `lernapps-content-growth`. Add the tasks of Code as slices, one per competency, in the guide's
      order, one call each: `npx --no -- lernapps plan add --at slices "<task>"`. Say in each which sub-agent may
      write it in parallel, if any.
- [x] Write "Content method": the guide's patterns, figures and components per slice. Anything new: map it as skill
      `lernapps-explainer-design` says, and say why the guide's patterns do not fit.
- [x] (skipped: Keine neue Komponente und keine interaktive Übung; die Werkstatt ist coding.) Draw a sketch of each new component or interactive exercise, in `.vibe/sketches/`.
- [x] Show the creator, short: goal, new competencies by chapter, slices; in plain words what learners see and do and
      what is new. At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Ja, der Plan für #496 Kap. 2 steht so; Musterseite feld. Die Fehlvorstellungen sind gut gewählt.

### Content method

#### Seiten (Kapitel 2 `reihen`, Klasse 9b)

- `das-brauchst-du` (recap informatik/variable, informatik/wiederholung-feste-anzahl): Chat 9b; Figuren vorgestellt
  (alle 14, Frau Berg Klassenlehrerin und Informatik); `klasse-9b.svg` als `labelled-figure` mit Namen in der Legende;
  Selbstcheck mit beiden iCan-Sätzen; kurzes Code-Beispiel `zahl = 3`, `for i in range(3):`; Link `variable` auf
  `coding` `#variable-1`; Galerie Stand 3 mit Frage „Und wenn die Daten in einer Reihe stehen?“. 1 Prüffrage.
- `feld` (feld-array): Einstieg Chat „neue Schließfächer, Nummer 0 bis 9“ und Frage „Welche Nummer hat das 4. Fach?“
  (3; Fehler 4). Begriffe Feld (Array), Element, Index, Länge; Merke: Index ab 0, letzter Index = Länge − 1; der Index
  ist die Nummer des Fachs, die Hausnummer des Elements. Python-Liste als Feld: `feld = [3, 5, 2, 6]`, `feld[1]`,
  `feld[1] = 9` (überschreibt). Unplugged: fünf Schachteln mit Nummern 0–4, Aufträge. Übungen: `generated` „Was liegt
  in feld[i]?“ (Feld aus Datei, Fehler: ab 1 gezählt, Index statt Wert), number letzter Index (Fehler: Länge),
  single-choice „Index von 5?“ (Index ↔ Wert), true-false „feld[1] = 9 macht das Feld länger“ (falsch), matching
  Begriffe.
- `werkstatt` (feld-array): `len(feld)` und `for i in range(len(feld))` erklärt (i = 0 … Länge − 1); je Werkstatt-Aufgabe
  feld-1…4 ein Satz und Link (de `https://lernapps.net/coding/app/#feld-n`, en `…/coding/en/app/#feld-n`). Übungen
  ohne Werkstatt: number „Was ist summe nach der Schleife?“ (Code-Block als material; Fehler: letztes Element
  vergessen, Indizes addiert), ordering Tauschen mit `merk`, single-choice `feld[len(feld)]` gibt einen Fehler, number
  „Wie oft läuft range(len(feld))?“ (Fehler Länge+1). Galerie Stand 4 mit Tabellenzeile Feld: „Direkt über den Index,
  ohne Weg.“ Rückblick auf beide Kapitel.

#### Engagement je Seite

- `das-brauchst-du`: Frage zum Code-Beispiel · Bild der Klasse, Selbstcheck · Galerie erinnert · Chat: neue Schließfächer.
- `feld`: „Welche Nummer hat das 4. Fach?“ · Schachteln legen, Code lesen, generated · Fächer sicher ansprechen · Frau
  Berg verteilt die Fächer.
- `werkstatt`: „Wie oft läuft die Schleife?“ · Code lesen, Werkstatt, ordnen · Galerie vollständig · die 9b programmiert
  in der Werkstatt.

#### Muster, Bilder, Daten

- Muster des Leitfadens (Zählen, Erkennen, Urteilen, Zuordnen, Ordnen) plus neu: **Code lesen** (`code`-Block als
  `material`, `number` mit Fehlern) und **`generated` aus Datei** (`src/data/felder.yaml`: Felder mit 5–6 Zahlen, je
  Datensatz Feld als Text, Index, Wert, Wert-bei-Index+1, damit Schritte jede Zahl zeigen). Neu, weil Kapitel 1 kein
  Programm zeigt.
- Bilder (eigene Zeichnung, CC-BY-4.0, Stil Kapitel 1): `schliessfaecher.svg` (Reihe von 5 Fächern mit Nummer 0–4 über
  der Tür, Inhalt sichtbar, Zahlen nur Ziffern), `galerie-4.svg`, Kopie `klasse-9b.svg` (Herkunft).
- Keine Komponente: Programmieren nur in `coding` (Regel 3), Lesen und Index-Fragen schaffen die Blöcke.

#### Begriffe (Fachprüfer vorab)

- de Feld (Array), Element, Index (Indizes), Länge; „Python nennt das Feld eine Liste; in der Werkstatt benutzen wir die
  Liste wie ein Feld: gleichartige Werte, Zugriff über den Index“. Feste Länge: „In der Werkstatt kann man keine Fächer
  anbauen, nur den Inhalt ändern.“ en array, element, index, length; „In Python, an array is written as a list.“
- Ein Satz „Es gibt Sprachen, die bei 1 zählen“, ohne Namen. `feld[-1]` nicht erwähnen.


## Code

<!--
- Build locally on the branch, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
- What you cannot decide: choose, write it under "Key decisions" with "(guess)", go on.
- The creator asks for a change: say your reading in one sentence first.
-->

### Tasks

- [x] `git switch -c increment/<NN>-<short name>` from `main`. Commit this plan on it.
- [x] Load skill `lernapps-cli`. Update the app as its section "Update" says. Commit the update alone and fix its
      findings before any content. The update replaces the `lernapps-*` skills: read again those you use.
- [x] Load skill `lernapps-explainer` and the content guide.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool:
      `.agents/skills/lernapps-explainer/references/blocks.md` and
      `.agents/skills/lernapps-explainer/references/exercises.md`. A foreign language: also
      `references/language-tasks.md` in the same folder. A component in the plan: also `references/components.md`.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Musterseite reihen/feld (feld-array): Chat 9b, Schließfächer ab 0, Unplugged mit Schachteln, Feld/Element/Index/Länge, feld[i] lesen und schreiben, Fehlvorstellung ab 1, Übungen (generated, number, matching, true-false); kein Sub-Agent
- [x] Wiederholung reihen/das-brauchst-du (recap variable, wiederholung-feste-anzahl): Figuren der 9b, klasse-9b.svg mit Herkunft, Galerie Stand 3; kein Sub-Agent
- [x] Seite reihen/werkstatt (feld-array): for i in range(len(feld)) erklären, feld-1 bis feld-4 erklärt und verlinkt (de/en), Code lesen, Tauschen ordnen, feld[len(feld)] als Fehler, Galerie Stand 4, Rückblick; kein Sub-Agent
<!-- tasks: slices (3 added): one per competency, as written in Plan -->
- [x] **Checkpoint:** the pattern page, after the first slice. A slice in a pattern the app already has: show it to
      the creator and go on. A new pattern: load skill `lernapps-learner-check`, do its learner check, fix what it
      finds, then ask the creator whether the others may follow it, and wait.
      Creator: Musterseite reihen/feld ist angenommen; das-brauchst-du und werkstatt folgen diesem Muster.
- [x] Update the content guide so that it describes the app as it is now (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every changed screen, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.

## Commit

<!--
- Publish with the creator's yes. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
-->

### Tasks

- [x] If pages or exercises changed, load skill `lernapps-explainer-self-assessment` and update the self-assessment
      as it says. Commit.
- [x] Load skill `lernapps-github`. Push the branch, open the preview pull request and see its checks to green, as it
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

### Phases reached

commit; Recherche, Plan, Musterseite und Veröffentlichen bestätigt; PR #6 gemergt (812dffc), Katalogeintrag beim
Orchestrator.

### Creator turns after the plan

3: Ja zur Musterseite (mit Hinweis auf nummerierte Werkstatt-Schritte und app-templates 0.33.1), Nachricht zum Merge
des Plan-PR, Ja zum Veröffentlichen.

### Where I had to guess

- `wiederholung-feste-anzahl` in die Sammel-Wiederholung, obwohl die Karte nur `variable` verlangt (vom Orchestrator
  bestätigt).
- Die Welt „Feld“ in `coding` hat nur „Start“ mit Rätseln, kein „Prüfen“: die Schritte auf der Seite folgen der
  Werkstatt, nicht der Vorgabe.
- Feld-3 braucht `if`, das weder Karte noch Kapitel verlangen: ein erklärender Satz statt einer eigenen Wiederholung.

### Lessons (für andere Sessions)

- Den Fachprüfer schon im Plan nach Kernbegriffen fragen hat Runden gespart; trotzdem fand er „speichern“ zu dünn
  geübt – Bausteinsätze mit zwei Verben (speichern und zugreifen) beide üben.
- Der Lernende löst Werkstatt-Aufgaben am besten selbst (Chromium mit HTTPS_PROXY): so fiel auf, dass `print` und
  `if` in der Werkstatt anders sind als auf der Seite.
- Beispiele auf der Seite verraten leicht die nächste Übung (Bildunterschrift, Merke, Code-Kommentar): nach jedem
  Text die folgende Übung gegenlesen.
- Bei `lernapps update` blieb app-templates zurück; Version prüfen und von Hand heben.
