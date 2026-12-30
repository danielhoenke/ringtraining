# Ringtraining

Trainings-App für Turnringe, gemacht fürs Handy. Sie läuft als Web-App im Browser, lässt sich auf dem Startbildschirm installieren und funktioniert auch ohne Internet.

## Was sie kann

- **8-Wochen-Programm** in zwei Profilen: Daniel mit Schwerpunkt Brust (3 Einheiten pro Woche), Krissi mit Schwerpunkt Bauch (1 Einheit pro Woche)
- **Übungen** mit Start- und Endbild, Anleitung und mehreren Schwierigkeitsstufen
- **Trainingsbegleitung** mit Pausentimer, Wiederholungen und Verlauf
- **Gemeinsame Wochenplanung** für Trainingstage, Abendessen und Einkaufsliste
- **65 Rezepte** mit Kochmodus, 23 davon mit Einstellungen für den Thermomix TM5
- **Favoriten** je Profil, die im Tagesmenü und im Wochenplan öfter vorkommen

## Installieren

**iPhone:** Seite in Safari öffnen, „Teilen“ antippen, dann „Zum Home-Bildschirm“.

**Android:** Seite in Chrome öffnen, im Menü „App installieren“ oder „Zum Startbildschirm hinzufügen“ wählen.

## Deine Daten

Alle Eingaben bleiben auf dem Gerät, im Speicher des Browsers. Es gibt kein Konto, keinen Server und keine Auswertung. Unter **Verlauf → Sicherung** lassen sich die Daten als Datei sichern und auf einem anderen Gerät laden.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App: Aufbau, Gestaltung und Logik |
| `manifest.webmanifest` | Name, Farben und Symbole für die Installation |
| `sw.js` | Offline-Betrieb |
| `icons/` | App-Symbole |

Es gibt keinen Build-Schritt. Zum Ausprobieren auf dem Rechner im Ordner `python3 -m http.server` starten und `http://localhost:8000` öffnen.

## Hinweise

Eiweißwerte sind gerundete Durchschnittswerte. Zeiten und Stufen für den Thermomix sind nicht am Gerät getestet: Geflügel und Hackfleisch immer auf Garzustand prüfen. Bei Schmerzen oder Vorerkrankungen vor dem Training ärztlich abklären.
