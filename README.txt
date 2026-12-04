# DAYFLOW — iPhone-first PWA

DAYFLOW ist eine mobile Web-App, die du auf dem iPhone über Safari zum Home-Bildschirm hinzufügen kannst. Sie nutzt einen eigenen DAYFLOW-Kalender (nicht Google Kalender), Aufgaben und Notizen.

## Diese Version enthält
- Eigenen Kalender: Termine anlegen und löschen
- Aufgabenliste: Aufgaben anlegen, abhaken und löschen
- Notizen: Gedanken lokal festhalten
- Schwarzes, elegantes Design mit Gold-Akzenten
- Responsive Darstellung für iPhone
- PWA-Manifest und Offline-Grundgerüst

## Noch nicht verbunden
- Gmail: Die Inbox-Ansicht ist ein Platzhalter. Gmail benötigt Google OAuth und eine sichere Server-Komponente. Niemals das Google-Passwort direkt in DAYFLOW eingeben.
- Cloud-Synchronisierung: Daten liegen derzeit lokal im Browser auf dem jeweiligen Gerät. Safari-Daten löschen oder ein Gerätewechsel kann sie entfernen.
- Push-Mitteilungen, Wetter, Geburtstage, Dokumentenablage und KI-Sprachassistent sind noch nicht aktiv.

## Kostenarm veröffentlichen — GitHub Pages
1. Auf dem Windows-PC die ZIP entpacken.
2. Kostenlos bei GitHub anmelden bzw. anmelden: https://github.com
3. Ein neues Repository namens `dayflow` erstellen. Für den einfachen Weg: Public auswählen.
4. Im Repository **Add file → Upload files** wählen und alle Dateien und den Ordner `.github` aus dem entpackten DAYFLOW-Ordner hochladen. Commit auf `main`.
5. Im Repository **Settings → Pages** öffnen. Bei **Build and deployment** als Source **GitHub Actions** wählen.
6. Unter **Actions** warten, bis „Deploy DAYFLOW to GitHub Pages“ erfolgreich durchgelaufen ist.
7. GitHub zeigt die veröffentlichte HTTPS-Adresse an (typisch `https://DEIN-NAME.github.io/dayflow/`).

Die Adresse auf dem iPhone in **Safari** öffnen.

## DAYFLOW auf dem iPhone installieren
1. In Safari die veröffentlichte DAYFLOW-Adresse öffnen.
2. Auf **Teilen** tippen.
3. **Zum Home-Bildschirm** wählen.
4. Namen DAYFLOW bestätigen und **Hinzufügen** tippen.
5. DAYFLOW über das neue Symbol öffnen.

Wichtig: Für die Installation als PWA muss die Seite über HTTPS laufen. Nicht aus der ZIP-Datei oder direkt über `file://` installieren.

## Sicherheit & Datenschutz
Diese Version sendet Kalender-, Aufgaben- und Notizdaten an keinen Server. Sie bleiben im lokalen Browser-Speicher des Geräts. Verwende für wichtige Informationen zusätzlich ein Backup. Die veröffentlichte Adresse ist öffentlich erreichbar; die App hat noch keine Benutzeranmeldung. Trage daher vorerst keine besonders vertraulichen Daten ein.
