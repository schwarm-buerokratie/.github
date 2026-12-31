# Schwarm-Bürokratie

**Eine Community pflegt offenes Schwarmwissen und Werkzeuge zu Verwaltungsvorgängen, mit denen KI-Agenten Menschen und Unternehmen sicher durch Anträge und Meldungen begleiten, beginnend mit Elterngeld, Wohngeld und Künstlersozialabgabe.**

Die Schwarm-Bürokratie ist ein offener Ort, an dem eine Community ihr Wissen über Verwaltungsvorgänge zusammenträgt: wer betroffen ist, was zusteht oder zu tun ist, welches Formular wo gilt und auf welcher Rechtsgrundlage. Zum Schwarmwissen gehören auch Werkzeuge wie Berechnungstools, Algorithmen und Plausibilitätsprüfungen. Wissen und Werkzeuge sind für KI-Agenten gebaut, frei zugänglich und nicht an einen Anbieter gebunden. [Welche Sprachmodelle sich eignen](https://github.com/schwarm-buerokratie/wissensbasis/blob/main/MODELLE.md), testen wir. Damit begleiten Agenten Menschen und Unternehmen sicher durch Anträge und Meldungen.

> **Stand:** Beta. Stabil wird das Projekt mit der Version 1.0, geplant für November 2027. Eine Förderung beim Prototype Fund ist beantragt. Ein erstes Modul, die Lohnsteuer-Anmeldung für Geschäftsführer der eigenen GmbH oder UG, gibt es als Testversion. Es ist vor der eigentlichen Planung entstanden, aus einem echten eigenen Fall: Die Lohnbuchhaltung der eigenen Firma sollte ohne Steuerbüro laufen. So sollen alle Module entstehen, bei jemandem, der den Vorgang selbst erledigen will. Du kannst es mit deinem eigenen Agenten [ausprobieren](https://github.com/schwarm-buerokratie/wissensbasis/blob/main/INSTALLATION.md).

## Das Problem

Ein landwirtschaftlicher Betrieb dokumentiert für die Agrarförderung, ein Onlineshop meldet seine Verpackungen, junge Eltern beantragen Elterngeld. All das kostet Zeit. Mittelständische Unternehmen stecken rund sieben Prozent ihrer Arbeitszeit in Bürokratie, Solo-Selbstständige fast neun Prozent (KfW 2025). Der Normenkontrollrat beziffert die Kosten auf 64 Milliarden Euro jährlich.

Wer diese Zeit immer wieder aufbringt, erlebt den Staat vor allem als Hürde. 79 Prozent halten ihn für überfordert, 2024 waren es 70 Prozent (dbb/forsa 2026). Wo Verwaltung so erlebt wird, fällt es schwer, an einen handlungsfähigen demokratischen Staat zu glauben.

Viel von diesem Aufwand ist Suchen, Verstehen und Ausfüllen. Dabei können KI-Agenten zuarbeiten, die für Menschen recherchieren und Formulare vorbereiten. Jede neunte Person nutzt das im Kontakt mit Behörden schon, weitere 27 Prozent können es sich vorstellen (Bitkom 2026). Ohne geprüftes, offenes Wissen raten die Agenten aber, und Fehler landen bei den Menschen.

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

An der [Lohnsteuer-Anmeldung](https://github.com/schwarm-buerokratie/wissensbasis/tree/main/module/lohnsteuer-anmeldung) erproben wir gerade Format und Werkzeuge. Geplant sind danach drei Vorgänge für drei Gruppen der Gesellschaft:

| Vorgang | Für wen |
|---|---|
| Elterngeld | Eltern |
| Wohngeld | Haushalte mit wenig Einkommen |
| Künstlersozialabgabe | Unternehmen, die Kunstschaffende beauftragen |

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
| November 2027 | Version 1.0, an echten Fällen geprüft, fünf Mitwirkende von außen |

Danach wächst der Schwarm, und jeder neue Vorgang kommt aus der Community. Von Dezember 2027 bis März 2028 folgen Patenschaften, feste Vereinbarungen mit Fachpartnern, das Verpackungsregister für den Onlinehandel, der Kinderzuschlag und eine dauerhafte Trägerschaft, etwa als gemeinnütziger Verein oder Stiftung.

## Mitmachen

Die Schwarm-Bürokratie braucht zwei Gruppen: Menschen, die mitbauen, und Menschen, die sie nutzen. Am Anfang suchen wir vor allem:

- Entwicklerinnen und Entwickler sowie Civic-Tech-Aktive, die schon mit eigenem KI-Agenten arbeiten,
- Menschen aus Beratungsstellen, Verbänden und Verwaltung, die Vorgänge fachlich kennen und prüfen wollen,
- alle, die einen Vorgang gut kennen, weil sie ihn selbst durchlaufen haben.

Welche Module als Nächstes entstehen, sammeln wir als [Modulwünsche](https://github.com/schwarm-buerokratie/wissensbasis/discussions): eintragen, hochvoten, testen oder als Modulpatin oder Modulpate übernehmen. Wie das abläuft, steht im [Modulweg](https://github.com/schwarm-buerokratie/wissensbasis/blob/main/MODULWEG.md). Fragen, Hinweise und Ideen gerne als Issue in der [Wissensbasis](https://github.com/schwarm-buerokratie/wissensbasis/issues). Wofür wir stehen und wie wir zusammenarbeiten, steht im [Manifest](https://github.com/schwarm-buerokratie/wissensbasis/blob/main/MANIFEST.md), die Einzelheiten in [Konzept](https://github.com/schwarm-buerokratie/wissensbasis/blob/main/KONZEPT.md) und [Roadmap](https://github.com/schwarm-buerokratie/wissensbasis/blob/main/ROADMAP.md).

## Die Repositories

- [wissensbasis](https://github.com/schwarm-buerokratie/wissensbasis): Module, Werkzeuge, Konzepte und Entscheidungen. Hier passiert die Arbeit.
- [.github](https://github.com/schwarm-buerokratie/.github): der Text dieser Startseite und die Vorlagen für Issues, die in allen Repositories gelten. Den Namen gibt GitHub vor.

## Lizenzen

- Code: [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)
- Wissen und Inhalte: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)
