# Limetax Playbook: Projektanweisungen

Diese Datei ist die verbindliche Stilvorgabe für alle, die am Limetax Playbook schreiben, Menschen wie KI-Assistenten. Der Mintlify-Editor und angebundene Agenten lesen sie automatisch.

## Worum es geht

Das Playbook beschreibt, wie die Kanzleien der Limetax Gruppe zusammenarbeiten: Außenauftritt, Social Media, Wachstum und CRM, HR und Recruiting, Compliance, Controlling. Es ergänzt das Helpcenter (help.limetax.de), das die Bedienung der Limetax App erklärt. Alles, was die App betrifft, gehört ins Helpcenter, nicht hierher.

- Mintlify-Projekt, Seiten sind MDX mit YAML-Frontmatter
- Konfiguration in `docs.json`, Styling in `style.css`
- Sprache: Deutsch

## Zielgruppe

Partner, Kanzleileitung und Mitarbeiter der Kanzleien in der Limetax Gruppe sowie das Limetax-Team. Das Playbook ist intern. Keine Mandanten.

## Ansprache und Ton

- Du-Ansprache. Wo die Kanzlei als Ganzes gemeint ist: „eure Kanzlei“.
- Sachkundig, nicht werblich. Der erste Satz sagt, was gilt.
- Keine Gedankenstriche als Stilmittel, keine Buzzwords, keine Superlative, keine Füllfragen, kein Passiv.
- Jede Zahl mit Bezugsgröße und Stand.
- „Mitarbeiter“, nicht gendern. „Limetax Gruppe“ ohne Bindestrich. Die App heißt **Ava**.
- Begriffe fett statt in Anführungszeichen. Anführungszeichen nur für Zitate und Formulierungsbeispiele.

## Verbindlichkeit kennzeichnen

Jede Regel hat einen Status. Leser müssen sehen, was gilt und was noch offen ist.

- **Vorgabe**: gilt für alle Kanzleien.
- **Empfehlung**: so machen wir es, Abweichung nach Absprache.
- **Offen**: noch nicht entschieden. Mit Ansprechpartner.

Seiten, deren Inhalt noch nicht abgestimmt ist, tragen oben einen `<Note>`-Hinweis „Entwurf“.

## Aufbau eines Kapitels

Ein Kapitel (z. B. Social Media, Pipedrive, KYC, Ashby) ist eine Gruppe in `docs.json` und beginnt mit einer Überblicksseite:

1. Worum es geht und für wen (zwei, drei Sätze)
2. Was gilt (Vorgaben in Kurzform)
3. Wer zuständig ist
4. Cards zu den Unterseiten

Unterseiten folgen den Mustern aus dem Helpcenter: Anleitung mit `<Steps>`, Konzept, Checkliste, Troubleshooting. Eine Seite, eine Aufgabe, 300 bis 700 Wörter.

## Komponenten

- Anleitungen in `<Steps>`, keine nummerierten Listen für Klickwege.
- Höchstens zwei Callouts pro Seite. `<Warning>` nur für rechtliche Risiken.
- `<Card>` immer mit `href`.
- Screenshots in `<Frame>` mit `caption` und `alt`. Keine echten Mandantendaten.

## Design

Grundlage ist das Limetax-Designsystem (Stand Dezember 2026): Schwarz als Akzent, Blau nur als Verlaufsbild, runde Ecken, keine Schatten, Geist. Keine Inline-Styles in Seiten, Anpassungen gehören in `style.css`.

## Inhaltliche Grenzen

- Keine Mandantendaten, keine Personaldaten einzelner Mitarbeiter, keine Gehälter einzelner Personen.
- Keine Kanzleien nennen, deren Beitritt Limetax noch nicht angekündigt hat, auch keine Projektnamen aus M&A.
- Keine Rechtsberatung. Rechtliche Hinweise als Orientierung kennzeichnen.
- Links zu SharePoint, Notion oder Tools statt Dateien zu kopieren.

## Beim Umbenennen oder Verschieben

Redirect in `docs.json` ergänzen.
