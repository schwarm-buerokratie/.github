# Schwarm-Bürokratie

**Schwarmwissen über Verwaltungsvorgänge, offen für alle.**

Die Schwarm-Bürokratie ist ein offener Ort, an dem eine Community ihr Wissen über Verwaltungsvorgänge zusammenträgt: wer betroffen ist, was zusteht oder zu tun ist, welches Formular wo gilt und auf welcher Rechtsgrundlage. Dazu kommen Werkzeuge wie Rechner, Algorithmen und Plausibilitätsprüfungen. Alles ist so aufbereitet, dass KI-Agenten Menschen und Unternehmen damit verlässlich zuarbeiten können, egal welches Modell und welchen Agenten jemand nutzt.

> **Stand:** Konzeptphase. Eine Förderung beim Prototype Fund ist beantragt. Code gibt es noch nicht, nur das Konzept und erste Tests mit GETTSIM.

## Das Problem

Bürokratie ist mehr als ein Antrag. Ein landwirtschaftlicher Betrieb dokumentiert für die Agrarförderung, ein Onlineshop meldet seine Verpackungen, junge Eltern beantragen Elterngeld. Das kostet Zeit: Mittelständische Unternehmen stecken rund sieben Prozent ihrer Arbeitszeit in Bürokratie, Solo-Selbstständige fast neun Prozent (KfW 2025). Der Normenkontrollrat beziffert die Kosten auf 64 Milliarden Euro im Jahr.

Viel von diesem Aufwand ist Suchen, Verstehen und Ausfüllen. Dabei können KI-Agenten helfen, und viele Menschen nutzen sie dafür schon. Ohne verlässliches, offenes Wissen raten die Agenten aber, und die Fehler landen bei den Menschen.

## Unser Ziel

Die Regeln einer offenen Gesellschaft sichern Fairness und Rechtsstaat. Wir wollen sie behalten und den Aufwand senken. Entlasten statt abschaffen, für beide Seiten: die Menschen, die Anträge stellen und Meldungen abgeben, und die Verwaltung, die sie bearbeitet.

Der Agent erklärt, rechnet, prüft und füllt vor. Die Person entscheidet und reicht selbst ein.

## Der Ansatz

Wir bauen keinen KI-Agenten. Die Schwarm-Bürokratie stellt vorhandenen Agenten Wissen und Fähigkeiten zur Verfügung.

- **Kern.** Werkzeuge, die jeder Vorgang braucht: PDF-Formulare ausfüllen, Dokumente auswerten, mit [GETTSIM](https://github.com/iza-institute-of-labor-economics/gettsim) rechnen, Angaben auf Plausibilität prüfen.
- **Module.** Jedes Modul beschreibt einen Vorgang als Markdown in Git, in einem offenen Format für Agenten. Blöcke mit festem Schema machen Bedingungen und Felder prüfbar, ein Skill beschreibt Ablauf und Grenzen. Ein weiterer Skill zeigt, wie man ein neues Feld erschließt: Quellen sammeln, Modul nach Vorlage anlegen, Testfälle schreiben.
- **Schwarm.** Nach einem abgeschlossenen Antrag wertet der Agent aus, was er gelernt hat und wo es hakte. Er entfernt Personendaten und reicht den Erfahrungsbericht nur mit Zustimmung der Person zur Prüfung ein. Tests und ein Prüf-Agent prüfen vor, Patinnen und Paten geben frei, Wächter melden Gesetzesänderungen.
- **Zugang.** Über das offene Model Context Protocol, unabhängig vom Modell, lokal oder als Dienst in der EU ohne gespeicherte Personendaten.

Wir binden vorhandene offene Projekte über Schnittstellen ein, statt sie nachzubauen.

## Die ersten Vorgänge

Wir beginnen mit drei Vorgängen für drei Gruppen der Gesellschaft:

| Vorgang | Für wen |
|---|---|
| Elterngeld | Familien |
| Wohngeld | Haushalte mit wenig Einkommen |
| Künstlersozialabgabe | Unternehmen und Selbstständige, die künstlerische oder publizistische Leistungen einkaufen |

Erste Tests mit GETTSIM: Ein Musterhaushalt beim Wohngeld stimmt auf den Euro mit dem Rechner des Bauministeriums überein, ein Musterfall beim Elterngeld bis auf wenige Cent mit der gesetzlichen Formel.

## Plan

Geplanter Förderzeitraum Juni bis November 2027:

| Monat | Meilenstein |
|---|---|
| Juni 2027 | Kern mit Werkzeugen für Formulare, Dokumente und Berechnung, Modulformat veröffentlicht, 20 Testfälle laufen |
| Juli 2027 | Elterngeld als erstes Modul mit Skill und Prüfungen, MCP-Server lokal nutzbar, erste Fachpartner prüfen mit |
| August 2027 | Formularkatalog für 16 Bundesländer, Wächter für Gesetze und Formulare laufen |
| September 2027 | Wohngeld, Dienst in der EU, Skill zum Erschließen neuer Felder |
| Oktober 2027 | Künstlersozialabgabe, Lernschleife und Beitragsweg offen, erste Beiträge von außen |
| November 2027 | Version 1.0, an echten Fällen geprüft |

Danach wächst der Schwarm und mit ihm das Wissen, Vorgang für Vorgang. Als Nächstes sind das Verpackungsregister für den Onlinehandel und der Kinderzuschlag vorgesehen.

## Mitmachen

Die Schwarm-Bürokratie braucht zwei Gruppen: Menschen, die mitbauen, und Menschen, die sie nutzen. Am Anfang suchen wir vor allem:

- Entwicklerinnen und Entwickler sowie Civic-Tech-Aktive, die schon mit eigenem KI-Agenten arbeiten,
- Menschen aus Beratungsstellen, Verbänden und Verwaltung, die Vorgänge fachlich kennen und prüfen wollen,
- alle, die einen Vorgang gut kennen, weil sie ihn selbst durchlaufen haben.

Fragen, Hinweise und Ideen gerne als Issue in der [Wissensbasis](https://github.com/schwarm-buerokratie/wissensbasis/issues).

## Lizenzen

- Code: [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)
- Wissen und Inhalte: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)
