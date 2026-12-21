---
name: helpcenter-update
description: Hält das Limetax Helpcenter (help.limetax.de, dieses Repo) synchron mit der Limetax App (ava.limetax.de). Holt einmal pro Woche alle Production-Releases aus Linear (Pipeline "Atlas - Production"), teilt die Tickets in groß, klein und rausgefiltert ein, schreibt die Änderungen nach AGENTS.md, nimmt Screenshots im Testmandanten 45000 auf, öffnet Pull Requests und postet die Wochenübersicht in Slack #helpcenter. Verwenden bei "Wochenlauf", "Release prüfen", "Helpcenter nachziehen", "was ist neu released", "Screenshots einsetzen", "Platzhalter ersetzen", "Seite für TEC-XXXX schreiben" oder wenn eine geplante Routine diesen Skill aufruft.
---

# Helpcenter-Update

Lies zuerst `AGENTS.md` im Repo-Root: Das ist die verbindliche Stilvorgabe für jede Zeile, die du schreibst. Dann `references/relevanz.md`: danach teilst du die Tickets ein.

| Modus | Wann | Ergebnis |
| --- | --- | --- |
| **Woche** | Montags per Routine oder auf Zuruf („Wochenlauf", „prüfe die Releases seit …") | Sammel-PR für kleine Änderungen, ein PR pro großer Änderung, Slack-Übersicht |
| **Ticket** | „Schreib die Seite für TEC-XXXX" | Ein PR für genau diese Änderung |
| **Screenshots** | Offene Platzhalter ersetzen | Bilder im Repo, Platzhalter ersetzt, Commit auf dem PR-Branch |

**Probelauf:** Sagt der Auftrag „Probelauf" oder „dry run", führst du alle Schritte bis zur Einteilung aus und schreibst die Änderungen als Vorschlag in deine Antwort. Du legst keinen Branch an, pushst nichts und schickst nichts nach Slack, außer der Auftrag nennt ausdrücklich ein Slack-Ziel für den Probelauf.

## Feste Regeln

- **Nie auf `main` pushen, nie mergen.** Lora reviewt und merged jeden PR selbst. Das ist das Stage-Gate: Nichts ist live, bevor Lora es freigibt.
- **Keine Kanzleinamen und keine Personen.** Tickets nennen Kanzleien als Label und oft in der Beschreibung. Das Repo ist öffentlich. Namen bleiben draußen: Seiten, Commits, PR-Texte, Slack.
- **Nur dokumentieren, was live und abgenommen ist.** Grundlage ist ein Release in *Atlas - Production*, nicht Staging.
- **Ticketnummer in jedem Commit.** Nur so findet der nächste Lauf, was schon dokumentiert ist.
- **Bereiche ohne Seite bleiben ohne Seite** (Liste in `references/relevanz.md`).
- **Keine Passwörter eingeben.** Für Screenshots muss Lora im Browser angemeldet sein.
- **Unsicherheit nicht überspielen.** Was du nicht sicher ablesen kannst, kommt als `{/* TODO Lora: … */}` an die Stelle und als Frage in den PR. In Slack höchstens drei Fragen.
- **In Linear nichts ändern**, keine Kommentare, keine Status.

## Modus Woche

### 0. Vorbereiten

1. `git fetch --prune`. Arbeite immer von aktuellem `origin/main`.
2. Lies im Slack-Kanal #helpcenter (`C0CQD95E87M`) die letzte Hauptnachricht „Helpcenter-Woche KW …“ und ihren Thread (`slack_read_thread`). Hat Lora dort Fragen beantwortet oder um etwas gebeten, setze das in diesem Lauf um und nenne es in der Übersicht unter „Aus dem Thread der Vorwoche".

### 1. Releases holen

1. Prüfzeitraum: von Montag der Vorwoche 06:00 UTC bis jetzt (ermittle die Zeit mit `date -u`). Auf Zuruf: der genannte Zeitraum.
2. `list_releases` mit `pipeline: "atlas-production"`, `orderBy: "createdAt"`, `createdAt: "-P9D"`. Das Werkzeug filtert nicht nach `completedAt`: Filtere selbst auf `completedAt` im Prüfzeitraum und auf Stufe „Released".
3. Für jedes Release `list_issues` mit `release: <slugId>` und den Feldern `title`, `labels`, `description`, `project`, `status`, `url`. Achte auf `hasNextPage`.

### 2. Schon erledigt?

Ein Ticket ist erledigt, wenn seine Nummer schon in einem Commit steht:

- `git log origin/main -i --grep "tec-XXXX"` (gemergt), oder
- `git log --remotes -i --grep "tec-XXXX"` (offener Branch, auch im Sammel-Branch einer Vorwoche).

Erledigte Tickets zählst du mit, schreibst aber nichts neu.

### 3. Einteilen

Lies Titel, Beschreibung und Kommentare (`list_comments`). Teile jedes Ticket nach `references/relevanz.md` ein: **groß**, **klein**, **rausgefiltert** oder in Ausnahmefällen **offen**.

Für den Code in `limetax/atlas`: in einem eigenen Klon außerhalb dieses Repos, nur lesen.

- **Diff:** `git log origin/main -i --grep "tec-XXXX"` findet den Squash-Commit, `git show <sha>` zeigt die Änderung.
- **Sichtbare Texte** stehen in `apps/web/src/lib/i18n/locales/de/*.ts`. Was Ava im Chat sagt, steht in deutschen Strings unter `apps/api/src`.
- **Live oder nicht:** Bindet eine Route in `apps/web/src/routes` (bzw. `apps/web/src/pages`) die Komponente ein, und schirmt ein Feature-Flag sie ab?

### 4. Schreiben

**Kleine Änderungen** kommen alle in einen Sammel-Branch der Woche: `helpcenter/woche-<JJJJ>-kw<NN>` von `origin/main`. Pro Ticket ein Commit, damit Lora einzelne Änderungen nachvollziehen kann.

**Große Änderungen** bekommen je einen eigenen Branch `helpcenter/tec-XXXX-<slug>` von `origin/main`, damit Lora sie getrennt freigeben oder liegen lassen kann. Gehören mehrere Tickets zu einer Funktion, stehen alle Nummern im Branch-Namen.

Für beide gilt:

1. Passende Seite finden: `docs.json` lesen, dann nach Begriffen aus der App suchen. Lieber eine bestehende Seite ergänzen als eine neue anlegen.
2. **Alle Erwähnungen prüfen.** Ändert sich ein Begriff, eine Spalte, ein Status: `git grep -n -i "<alter Begriff>"` und alle Treffer im selben Branch nachziehen.
3. Schreiben nach `AGENTS.md`: Du-Ansprache, erster Satz beantwortet die Frage, Fachbegriffe exakt, Klickwege in `<Steps>`, UI-Elemente fett, Menüpfade mit Pfeil, höchstens zwei Callouts.
4. **Begriffe aus der App übernehmen**, nie aus dem englischen Tickettitel übersetzen.
5. Neue Seite: in `docs.json` in die passende Gruppe eintragen. Umbenannte oder verschobene Seite: Redirect in `docs.json`.
6. Prüfen vor dem Commit: `node -e "require('./docs.json')"`, jede Seite hat `title` und `description`.

### 5. Screenshots

Jede Änderung, die etwas Sichtbares beschreibt, braucht ein Bild. Ablauf und Regeln in `references/screenshots.md`.

- **Browser mit angemeldeter App verfügbar** (lokaler Lauf mit Claude in Chrome, Lora ist auf `ava.limetax.de` angemeldet): Nimm die Bilder im Testmandanten 45000 direkt auf, prüfe jedes Bild und setze es ein.
- **Kein Browser oder nicht angemeldet** (Cloud-Routine, Anmeldeseite erscheint): Setze einen Platzhalter mit Zielpfad und zähle ihn als offen.

  ```mdx
  {/* TODO Screenshot: <was zu sehen ist, welche Ansicht, welcher Zustand> -> images/<gruppe>/<dateiname>.png */}
  ```

Lässt sich ein Zustand im Testmandanten nicht herstellen (z. B. fehlende Daten), nicht improvisieren: Platzhalter lassen und in der Übersicht nennen.

### 6. Pull Requests

Push der Branches, dann PR gegen `main` mit `gh pr create` (Vorlagen in `references/pr-vorlage.md`). Gibt es kein `gh`, schreib den Compare-Link `https://github.com/limetax/docs/compare/main...<branch>` in die Übersicht.

### 7. Slack-Übersicht

Am Ende jedes Laufs in #helpcenter (`C0CQD95E87M`) eine Hauptnachricht und die Details als Antwort im Thread, auch wenn nichts zu tun war. Format und Ablauf in `references/slack-vorlage.md`. Keine Direktnachricht.

Die Hauptnachricht ist eine Liste aus drei Teilen: relevante Änderungen mit Link zum Freigeben im Mintlify-Editor, rausgefilterte Tickets in verständlichen Gruppen, Fragen an Lora mit Kontext. Schreib für einen Menschen, der die Tickets nicht kennt: keine Ticketnummer ohne Beschreibung.

Prüfe vor dem Senden: Alle Kategorien zusammen ergeben die Zahl der Tickets in den Releases.

## Modus Ticket

Wie Modus Woche ab Schritt 2, nur für die genannten Tickets. Kleine Änderungen auf einem eigenen Branch `helpcenter/tec-XXXX-<slug>`. Bei „Seite X nachziehen" ohne Ticket: abgeschlossene Tickets zum Thema in Linear suchen (`list_issues` mit `query`, `state: "Done"`) und über `get_issue` mit `includeReleases` prüfen, dass sie in *Atlas - Production* released sind.

## Modus Screenshots

Siehe `references/screenshots.md`. Kurz:

1. Offene Platzhalter finden: `git grep -n "TODO Screenshot"` auf dem genannten Branch oder auf allen offenen `helpcenter/*`-Branches.
2. Lora ist auf `https://ava.limetax.de` angemeldet. Du gibst keine Zugangsdaten ein.
3. Nur im Testmandanten 45000 (Limetax GmbH) arbeiten.
4. Pro Platzhalter: Ansicht herstellen, aufnehmen, Bild ansehen und gegen den Platzhaltertext prüfen, unter dem Zielpfad speichern, Platzhalter durch `<Frame>` ersetzen.
5. Commit auf den PR-Branch, push. Danach Liste der Bilder mit allem, was Lora sich ansehen sollte.

## Vor jedem Schreiben prüfen

Branches werden nach dem Merge gelöscht, und Lora merged oft zwischendurch. Bevor du auf einem bestehenden Branch weiterarbeitest: `git fetch --prune` und prüfen, ob der Branch noch existiert und ob er schon gemergt ist. Ist er gemergt, neuen Branch von `main` anlegen.
