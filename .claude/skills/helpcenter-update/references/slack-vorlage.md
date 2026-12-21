# Slack-Wochenübersicht

Pro Lauf **eine kurze Hauptnachricht** in #helpcenter (`C0CQD95E87M`) und **eine Antwort im Thread** mit den Details. So bleibt der Kanal übersichtlich: Im Kanal steht pro Woche nur eine Zeile, alles andere im Thread. Slack-mrkdwn, auf Deutsch, keine Direktnachricht.

## Ablauf

1. Hauptnachricht mit `slack_send_message` an `C0CQD95E87M` senden. Den zurückgegebenen Zeitstempel (`ts`) merken.
2. Details mit `slack_send_message` an denselben Kanal und `thread_ts: <ts der Hauptnachricht>` senden.
3. Klappt der Thread-Post nicht, die Details nicht in den Kanal posten, sondern im Ergebnis des Laufs melden.

## Links

- **Helpcenter-Seite:** `https://help.limetax.de/<pfad ohne .mdx>`, z. B. `https://help.limetax.de/rechnungen/belegansicht`. Neue Seiten sind erst nach dem Merge live: „(neu, live nach Merge)" dahinter.
- **PR:** `https://github.com/limetax/docs/pull/<nr>`, ohne PR der Compare-Link.
- **Ticket:** `https://linear.app/limetax/issue/TEC-XXXX`.

Link-Syntax in Slack: `<https://…|Linktext>`.

## Hauptnachricht (im Kanal)

```
*Helpcenter-Woche KW <NN>* (<TT.MM.> – <TT.MM.JJJJ>)
<n> groß · <n> klein · <n> rausgefiltert[ · <n> Fragen an Lora] · Freigeben: <PR-Link|Sammel-PR>[, <PR-Link|Excel-Seite>]
Details im Thread 👇
```

Höchstens drei Zeilen. Keine Ticketnummern, keine Aufzählungen.

## Thread-Antwort (Details)

```
*Releases* <v…> bis <v…> · <n> Tickets

*Größere Änderungen und neue Seiten (<n>)*
• <Seiten-Link|Seitentitel> (neu | neuer Abschnitt): <was sich für die Kanzlei ändert, ein Satz> · <Ticket-Link|TEC-XXXX> · <PR-Link|PR #nr>

*Kleinere Änderungen an bestehenden Seiten (<n>)* · <PR-Link|Sammel-PR #nr>
• <Seiten-Link|Seitentitel>: <was geändert wurde, ein halber Satz> · <Ticket-Link|TEC-XXXX>

*Rausgefiltert (<n>):* TEC-XXXX, XXXX (<Grund>), TEC-XXXX (<Grund>), …

*Screenshots:* <n> eingesetzt, <n> offen[ (<Seitentitel>, <Seitentitel>)]
[*Aus dem Thread der Vorwoche:* <was umgesetzt wurde>]
[*Fragen an Lora (bitte hier im Thread antworten):*
• TEC-XXXX <Titel>: <eine Frage, mit einem Satz beantwortbar>]
```

## Regeln

- Kategorien ohne Einträge: Zeile mit „keine" statt weglassen.
- **Rausgefiltert** ist eine einzige Zeile, kommagetrennt, Grund in 1–3 Wörtern: „intern", „Fix", „Ava-Verbesserung", „Flag", „Bereich ohne Seite", „Hintergrund", „Performance". Gleiche Gründe zusammenfassen.
- Tickets, die schon in einem früheren Lauf dokumentiert wurden, am Ende der Zeile als `schon dokumentiert (<n>)`.
- Ein Eintrag mit mehreren Seiten: erste Seite verlinken, weitere als `+ <n> weitere Seiten`.
- Höchstens drei Fragen.
- Keine Kanzleinamen, keine Personen.
- Keine Releases: nur die Hauptnachricht `*Helpcenter-Woche KW <NN>:* keine Production-Releases seit <Datum>.` ohne Thread.
- Der nächste Lauf liest **den Thread** der letzten Hauptnachricht (`slack_read_thread`), weil Loras Antworten dort stehen.
