# Design-Check für index.html

Blick wie ein erfahrener UI-Designer: die 5 größten Probleme beim Aussehen
und bei der Bedienung. Jedes ist einer Gestaltungsregel zugeordnet.

---

## 1. Die Neongrün-Schrift ist kaum lesbar — Regel: **Lesbar**

Badges („offen"), Themen-Kärtchen, der „Über StudyBuddy"-Link und der aktive
Leisten-Knopf benutzen `--farbe-haupt` (`#11fa00`) als Textfarbe auf weißem
Grund. Neongrün auf Weiß hat einen Kontrast von nur ca. 1,6:1 — lesbar wären
4,5:1. In `design.css` steckt dafür schon die Lösung: `--farbe-haupt-text`
(`#097d00`, dunkler) — aber sie wird nirgendwo benutzt.

**Idee zur Verbesserung:** Für Text auf hellem Grund überall
`--farbe-haupt-text` nehmen, `--farbe-haupt` nur für Flächen (Knöpfe).

## 2. Viel zu kleine Touch-Ziele — Regel: **Daumen-tauglich**

Die Abhak-Kästchen sind nur 20×20 px, der zarte Knopf „➕ Prüfung hinzufügen"
kommt auf ca. 30 px Höhe. Ein Daumen trifft so oft daneben.

**Idee zur Verbesserung:** Alles Antippbare auf mindestens 44×44 px vergrößern
(z. B. größere Kästchen mit Klick-Polster, höheren zarten Knopf).

## 3. „Hinzufügen" passiert unsichtbar — Regel: **Klare Rückmeldung**

Legt man eine Aufgabe an, hängt die neue Zeile unten an einer Liste, die
über dem Eingabefeld liegt — auf dem Handy also außerhalb des Bildschirms.
Kein Hinweis, nichts blinkt. Man weiß nicht, ob es geklappt hat. Gleiches
beim Thema hinzufügen.

**Idee zur Verbesserung:** Kurze Bestätigung zeigen (wie beim Lernplan mit
„Plan ist fertig! ✅") oder die Liste unter die Eingabe legen und dorthin
scrollen.

## 4. Auf dem Startbildschirm ist alles gleich wichtig — Regel: **Wichtiges zuerst**

Die drei Karten („Heute dran", „Offene Aufgaben", „Nächste Prüfung") sehen
exakt gleich aus — das Wichtigste („Heute dran") springt nicht heraus. Oben
kostet die Kopfzeile Platz mit „Klick-Dummy · Beispieldaten…" — Info für
Entwickler, nicht für Nutzer.

**Idee zur Verbesserung:** „Heute dran" als große erste Karte hervorheben,
den Kopfzeilen-Text kürzen oder weglassen.

## 5. Knöpfe sehen dreimal anders aus — Regel: **Einheitlich**

Es gibt große gefüllte Knöpfe, kleine zarte Knöpfe und einen nackten
Text-Link — ohne erkennbares System, welche Art wann dran ist. Dazu mischen
sich drei Ecken-Stile (10 px, 14 px, rund), und ein veralteter Kommentar
behauptet, der aktive Leisten-Knopf sei „blau" — er ist längst grün.

**Idee zur Verbesserung:** Zwei klare Knopf-Arten festlegen (eine für die
Hauptaktion, eine für alles andere) und Ecken einheitlich mit `--ecke`
aus design.css runden.
