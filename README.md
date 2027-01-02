# Kurvenkönig

Ein 3D-Gokart-Rennen fürs Handy, direkt im Browser. Keine Installation, keine Abhängigkeiten: Das ganze Spiel steckt in `index.html`.

**Spielen:** https://jengelhart86-rgb.github.io/Kurvenk-nig/ (sobald GitHub Pages eingeschaltet ist)

**In VR spielen (Meta Quest):** https://jengelhart86-rgb.github.io/Kurvenk-nig/vr/ im Browser der Brille öffnen und „In VR fahren“ wählen.

## Strecken

- **Sommerring:** schnelle Runde durchs Grüne
- **Schneepass:** vereiste, rutschige Fahrbahn
- **Nachtkurs:** nasse Straße, Scheinwerfer und Polarlicht
- **Imbiss-Irrsinn:** Waffelstraße mit zwei Loopings und drei Sprüngen über Ketchup-Flüsse
- **Darmstadt:** Runde durch die Innenstadt mit Luisenplatz, Schloss, Marktplatz und Kuppelkirche, dazu Badeenten, Bembel und Kulleraugen. Straßenverlauf nach Kartendaten © OpenStreetMap-Mitwirkende

## Steuerung

| Aktion | Handy | Tastatur |
| --- | --- | --- |
| Lenken | linker Daumen | Pfeiltasten oder A / D |
| Drift, in der Luft Trick | Drift | Leertaste |
| Extra einsetzen | runder Knopf | E oder Umschalt |
| Bremsen | Bremse | Pfeil runter oder S |
| Pause | Pause-Knopf | P oder Esc |

Gas läuft automatisch. Einen Drift halten, bis die Funken blau oder orange werden, und loslassen gibt Turbo.

## Fahrer und Titel

Beim Öffnen fragt das Spiel, wer fährt. Wer gewinnt, bekommt eine Krone und wird Kurvenking oder Kurvenqueen. Ein Link mit Namen am Ende wählt den Fahrer direkt aus, zum Beispiel `…/Kurvenk-nig/#Stephanie`.

## Zeitfahren und Bestenliste

Im Zeitfahren fährt man allein, gezählt wird die schnellste Runde. Die Lenkhilfe ist für alle gleich. Es gibt keinen Server: Der Knopf „Per WhatsApp teilen“ verschickt einen Link, der alle Zeiten enthält. Wer ihn öffnet, bekommt sie in die eigene Bestenliste übernommen, und die schnellere Zeit zählt.

## VR-Fassung

VR ist kein zweites Spiel, sondern ein Modus derselben `index.html`. Strecken, Fahrphysik, Gegner und Bestenliste gibt es nur einmal, jede Änderung gilt deshalb sofort für Handy und Brille. Der Ordner `vr/` leitet nur weiter.

| Aktion | Quest |
| --- | --- |
| Lenken | Stick, oder beide Greiftasten halten und wie ein Lenkrad drehen |
| Drift, in der Luft Trick | Trigger rechts |
| Extra einsetzen | A oder Trigger links |
| Bremsen | B |
| Blick neu ausrichten | X |
| Cockpit oder von hinten | Y |
| Menü | Stick drücken |

Mit „Komfort“ verdunkelt sich der Rand in schnellen Kurven, und Loopings sieht man von außen. Ohne Komfort fährt man sie kopfüber mit.

## Technik

Eigene WebGL2-Engine in reinem JavaScript. Bestzeiten liegen nur im Browser des jeweiligen Geräts. Ruckelt es, im Menü **Grafik** auf „Flott“ stellen.
