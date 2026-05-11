# zahlenzwillinge

# 🎴 Zahlenzwillinge – Memory

Ein browserbasiertes Memory-Spiel für den Zahlenraum-Einstieg in der 1. Klasse. Kinder finden Paare identischer Zahlen – ganz ohne Lesen, dank visueller Auswahlbuttons.

**[▶ Demo spielen](https://denkwerk-schule.github.io/zahlenzwillinge-memory/)**

---

## Idee

Klassisches Memory, angepasst für den frühen Mathematikunterricht: Statt Bilder werden Zahlen gepaart. Wer findet alle Zahlenzwillinge?

Die Besonderheit: Da Erstklässler:innen Zahlen erst lernen, sind alle Einstellungen rein visuell wählbar – keine Ziffern, keine Wörter auf den Buttons.

---

## Funktionen

### Kartenanzahl wählen
Vier Buttons zeigen die Auslegeordnung der Karten als Miniatur-Vorschau:

| Symbol | Karten | Paare |
|--------|--------|-------|
| 3 × 2 | 6      | 3     |
| 4 × 2 | 8      | 4     |
| 5 × 2 | 10     | 5     |
| 4 × 3 | 12     | 6     |

### Zahlenraum wählen
Drei Hundertertafeln zeigen farbig, welche Zahlen im Spiel sind:

- **bis 10** – erste Zeile farbig
- **bis 20** – erste zwei Zeilen farbig
- **bis 100** – alle Zeilen farbig

### Spielablauf
- Klick auf **Start** → Sidebar und Header verschwinden, Karten füllen den ganzen Bildschirm
- Zwei Karten aufdecken → bei **Match** bleiben beide offen (türkiser Rahmen, Pop-Animation)
- Bei **keinem Match** → roter Puls, beide Karten drehen sich nach 2 Sekunden zurück
- Alle Paare gefunden → Sidebar kehrt zurück, Auswertung mit Lob erscheint

---

## Technisches

- Reines HTML/CSS/JavaScript – kein Framework, keine Abhängigkeiten
- Funktioniert offline, direkt im Browser
- Responsive (Tablet und Desktop)
- GitHub Pages-ready: einfach `index.html` umbenennen oder so verlinken

---

## Einsatz

Gedacht für den Einsatz am interaktiven Whiteboard, auf Tablets oder als Lernstation am Computer. Das Spiel eignet sich für:

- Einstieg in den Zahlenraum bis 10, 20 oder 100
- Differenzierung (kleinere/grössere Zahlräume, mehr/weniger Karten)
- freies Üben in Einzel- oder Partnerarbeit

---

## Entwickelt von

[Pädagogische Hochschule Graubünden (PHGR)](https://www.phgr.ch) · [denkwerk-schule](https://github.com/denkwerk-schule)

Lizenz: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)