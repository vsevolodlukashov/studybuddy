# DESIGN.md – Design-System für StudyBuddy

StudyBuddy ist ein ruhiger Lernhelfer für eine Person. Das Design soll sich
anfühlen wie: **Ruhig & klar, frisch & motivierend.**

**Vorbild:** Google Keep – ruhige, weiße Flächen, klare Struktur und der
gelbe Akzent eines Haftzettels – mit der motivierenden Abhak-Energie einer
To-do-App.

**Wo das umgesetzt ist:** Alle Tokens stehen in `design.css`. Die
Dunkel-Modus-Farben schalten automatisch um, wenn das Gerät im Dunkel-Modus
ist (`prefers-color-scheme: dark`) – die App muss dafür nichts tun.

---

## 1. Tokens

Tokens sind benannte Werte (Variablen). Statt eine Farbe fest
einzuprogrammieren, benutzt man den Namen – so sieht überall gleich aus und
lässt sich an einer Stelle ändern.

### Farben (Hell-Modus)

| Token | Wofür |
| --- | --- |
| `--farbe-haupt` `#ffdd2d` | Das Gelb der App – die Fläche für die wichtigsten Knöpfe und große Markierungen. |
| `--farbe-auf-haupt` `#1b1f24` | Die Schriftfarbe, die AUF gelben Flächen liegt – fast schwarz, damit Knöpfe lesbar bleiben. |
| `--farbe-haupt-text` `#806f17` | Das Gelb als Schrift- und Rahmenfarbe auf hellem Grund – ein dunkler Olivton, damit es lesbar bleibt. |
| `--farbe-hintergrund` `#f6f7f9` | Der Hintergrund der ganzen Seite, auf dem die Karten liegen. |
| `--farbe-flaeche` `#ffffff` | Die Fläche von Karten, Eingabefeldern, Hinweisen und der unteren Leiste. |
| `--farbe-text` `#1b1f24` | Der normale Text auf Flächen. |
| `--farbe-text-leise` `#59626e` | Der leise Text für Nebensächliches – Datum, kleine Erklärungen, Beschriftungen von Karten. |
| `--farbe-rand` `#dde1e6` | Dünne Rahmen und Trennlinien. |
| `--farbe-erfolg` `#1e7b4a` | Das Grün für „erledigt" und für Erfolg-Hinweise. |
| `--farbe-fehler` `#b42318` | Das Rot für Fehler-Hinweise. |

### Dunkel-Modus (ändert sich automatisch)

| Token | Wert | Wofür |
| --- | --- | --- |
| `--farbe-hintergrund` | `#14171c` | Fast schwarzer Seitenhintergrund. |
| `--farbe-flaeche` | `#1e232a` | Dunkelgraue Kartenfläche. |
| `--farbe-text` | `#e8ebf0` | Heller Text auf den dunklen Flächen. |
| `--farbe-text-leise` | `#a1aab6` | Leiser Text – im Dunkeln muss „leise" heller sein, nicht dunkler. |
| `--farbe-rand` | `#343b46` | Dunklere Rahmen und Trennlinien. |
| `--farbe-haupt-text` | `#ffdd2d` | Im Dunkeln ist das helle Gelb selbst gut lesbar – darum wird der Hauptfarben-Text hier hell. |
| `--farbe-erfolg` | `#4ade80` | Helleres Grün, damit es auf dunklem Grund lesbar bleibt. |
| `--farbe-fehler` | `#f87171` | Helleres Rot, damit es auf dunklem Grund lesbar bleibt. |

Alle anderen Tokens (`--farbe-haupt`, `--farbe-auf-haupt`, …) bleiben im
Dunkel-Modus gleich.

### Schrift und Größen

| Token | Wert | Wofür |
| --- | --- | --- |
| `--schrift` | `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` | Die Schrift des Geräts – nichts wird aus dem Internet geladen. |
| `--text-normal` | `16px` | Die normale Textgröße – und die Untergrenze für alles, was man lesen muss. |
| `--text-gross` | `20px` | Für wichtige Werte, z. B. das Thema, das heute dran ist. |
| `--text-titel` | `28px` | Für den App-Namen und Bildschirm-Titel. |
| `--abstand` | `16px` | Der Standard-Abstand – Innenabstand von Karten und Abstand zwischen Elementen. |
| `--ecke` | `12px` | Die Ecken-Rundung – bei Karten, Knöpfen und Feldern gleich. |

---

## 2. Komponenten

### Knopf – Haupt (die wichtigste Aktion eines Bildschirms, z. B. „Lernplan erstellen")

Ein gefüllter Knopf: gelbe Fläche, dunkle Schrift, gut sichtbar. Er kommt
pro Bildschirm höchstens einmal vor.

- Fläche `--farbe-haupt`, Schrift `--farbe-auf-haupt`, Ecken `--ecke`,
  Höhe mindestens 44 Pixel, Schrift `--text-normal` und fett.
- **Hover:** Die Fläche wird etwas dunkler (das Gelb mit etwas `--farbe-text`
  gemischt).
- **Fokus:** Eine 2-Pixel-Umrandung in `--farbe-haupt-text` mit etwas Abstand
  zur Knopffläche – damit man ihn auch mit der Tastatur sieht.
- **Deaktiviert:** Fläche `--farbe-rand`, Schrift `--farbe-text-leise`,
  kein Hover-Effekt, Mauszeiger „verboten".

Nutzt: `--farbe-haupt`, `--farbe-auf-haupt`, `--farbe-haupt-text`,
`--farbe-rand`, `--farbe-text-leise`, `--ecke`, `--text-normal`.

### Knopf – Neben (alles Zweitrangige, z. B. „Prüfung hinzufügen")

Ein ruhiger Knopf: helle Fläche mit Rahmen, damit er nicht mit dem
Hauptknopf konkurriert.

- Fläche `--farbe-flaeche`, 1-Pixel-Rahmen in `--farbe-haupt-text`,
  Schrift in `--farbe-haupt-text`, Ecken `--ecke`, Höhe mindestens 44 Pixel.
- **Hover:** Die Fläche bekommt eine ganz zarte Gelb-Tönung (mit
  `color-mix` aus `--farbe-haupt` und `--farbe-flaeche` gemischt).
- **Fokus:** Wie beim Hauptknopf – 2-Pixel-Umrandung in `--farbe-haupt-text`.
- **Deaktiviert:** Rahmen `--farbe-rand`, Schrift `--farbe-text-leise`,
  kein Hover-Effekt.

Nutzt: `--farbe-flaeche`, `--farbe-haupt-text`, `--farbe-haupt`,
`--farbe-flaeche`, `--farbe-rand`, `--farbe-text-leise`, `--ecke`,
`--text-normal`.

### Karte

Der Baustein für alle Inhalte: Startkarten, Listen, Formulare.

- Fläche `--farbe-flaeche`, 1-Pixel-Rand `--farbe-rand`, Ecken `--ecke`,
  Innenabstand `--abstand`.
- Kleine Überschrift in `--farbe-text-leise`, wichtige Werte in
  `--text-gross`, Begleittext in `--text-normal` bzw. `--farbe-text-leise`.

Nutzt: `--farbe-flaeche`, `--farbe-rand`, `--ecke`, `--abstand`,
`--farbe-text-leise`, `--text-gross`, `--text-normal`.

### Eingabefeld mit Beschriftung

Jedes Feld hat eine Beschriftung (label) darüber – niemals nur den
Platzhalter, denn der verschwindet beim Tippen.

- **Beschriftung:** Text `--farbe-text`, mindestens `--text-normal` (16 px),
  fett, kleiner Abstand zum Feld.
- **Feld:** Fläche `--farbe-flaeche`, 1-Pixel-Rand `--farbe-rand`,
  Ecken `--ecke`, Höhe mindestens 44 Pixel, Schrift `--text-normal`
  in `--farbe-text`.
- **Fokus:** 2-Pixel-Umrandung in `--farbe-haupt-text` mit etwas Abstand.

Nutzt: `--farbe-text`, `--text-normal`, `--farbe-flaeche`, `--farbe-rand`,
`--farbe-haupt-text`, `--ecke`.

### Hinweis – Erfolg (z. B. „Plan ist fertig! ✅")

- Fläche bleibt `--farbe-flaeche` (keine volle grüne Fläche!),
  1-Pixel-Rand in `--farbe-erfolg`, Text in `--farbe-erfolg`,
  Ecken `--ecke`, Innenabstand `--abstand`, Schrift `--text-normal`.

Nutzt: `--farbe-flaeche`, `--farbe-erfolg`, `--ecke`, `--abstand`,
`--text-normal`.

### Hinweis – Fehler (z. B. „Bitte Datum eintragen")

- Gleicher Aufbau wie der Erfolg-Hinweis, aber mit `--farbe-fehler` für
  Rand und Text.

Nutzt: `--farbe-flaeche`, `--farbe-fehler`, `--ecke`, `--abstand`,
`--text-normal`.

---

## 3. Regeln

1. Jede Farbe, Schrift und jeder Abstand kommt aus den Tokens – im HTML
   steht kein fester Farbwert, keine feste Schrift, kein fester Abstand.
2. Text ist mindestens 16 Pixel (`--text-normal`).
3. Kontrast: Text zum Hintergrund mindestens 4,5 zu 1.
4. Knöpfe sind mindestens 44 Pixel hoch – daumen-tauglich.
5. Text, Links und Rahmen in der Hauptfarbe nutzen immer
   `--farbe-haupt-text` – nie das helle `--farbe-haupt`.
6. Schrift auf Flächen in der Hauptfarbe (z. B. Knöpfe) nutzt immer
   `--farbe-auf-haupt`.
7. Hinweise für Erfolg und Fehler bekommen einen farbigen Rand und Text in
   der Farbe – keine volle Farbfläche.
8. Schriften kommen nur vom Gerät (`--schrift`) – nichts aus dem Internet
   laden.

---

*Stand: `design.css` nutzt diese Tokens schon. Die Komponenten in
`index.html` halten die Regeln noch nicht überall ein – die offenen Punkte
stehen in `design-check.md`.*
