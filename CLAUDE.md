# CLAUDE.md – StudyBuddy

## Worum es geht

StudyBuddy ist eine kleine App, die Schülern, Studenten und Azubis hilft,
ihr Lernen zu organisieren: Prüfungstermine und Lernthemen eintragen,
automatisch einen Lernplan erstellen, Aufgaben abhaken. Alle Daten bleiben
lokal auf dem Gerät – ohne Login und ohne Konto.

## Die wichtigste Datei

**SPEC.md** ist die Spezifikation des Projekts. Lies sie vor jeder größeren
Aufgabe.

## Regeln für Claude

- Antworte auf Deutsch und einfach – ich bin Anfänger.
- Baue immer nur einen Schritt und erkläre danach in 3 Sätzen, was du
  gemacht hast.
- Nutze nur erfundene Beispieldaten.
- Halte dich an Version 1 aus SPEC.md. Frag nach, bevor du etwas Größeres
  hinzufügst.

## Design

- Halte dich bei jeder Änderung an DESIGN.md.
- Nutze nur Farben, Schriften und Abstände aus den Tokens in styles.css.
  Keine festen Farbwerte im Code.
- Neue Komponenten trägst du zuerst in DESIGN.md ein.
- Öffne keinen Browser und starte keinen Server. Ich prüfe selbst in der
  Vorschau.

## Sicherheit

- Schreibe nie Passwörter, Schlüssel oder Tokens in Code-Dateien.
  Geheimnisse stehen nur in .env.
- Lies die .env nicht und zeig ihren Inhalt nie an.
- Die .env muss immer in der .gitignore stehen.
- Lade nichts zu GitHub hoch, ohne mich vorher zu fragen.
