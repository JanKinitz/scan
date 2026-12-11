# Scan – Projektregeln für Claude

Persönliche Dokumentenscanner-App (PWA) für Android (Xiaomi 14, Chrome). Scannt, erkennt Text auf dem Gerät,
benennt und ordnet per KI und legt PDFs themenbezogen in OneDrive unter `Scans/<Ordner>/` ab.
Bedienung und Einrichtung: `README.md`.

## Harte Regeln

1. **Sprache:** Oberfläche und Kommunikation durchgehend auf Deutsch, auch zwischendurch keine englischen Antworten.
2. **Datenschutz zuerst:** Bilder verlassen das Handy nur beim Upload ins eigene OneDrive. Für die KI geht nur ein
   gekürzter, geschwärzter Textauszug an die eigene Azure-Funktion (`relay/`). Keine fremden KI-Dienste, kein fremder
   Code zur Laufzeit (Bibliotheken liegen in `lib/`). Kein Self-Hosting zu Hause möglich (kein PC/NAS läuft dauerhaft).
3. **KI:** Azure OpenAI im eigenen Azure-Konto (Ressource `jankinitz-scan-oai`, Bereitstellung `scan`). GitHub Models
   ist abgeschaltet, KI im Browser (WebGPU) lief nicht stabil – beides nicht wieder einführen.
   Schnell-Scan nutzt die KI **immer**; nur im manuellen Schritt-für-Schritt-Scan lässt sie sich pro Dokument abschalten.
   Ohne Netz oder bei Fehlern greifen die Regeln.
4. **Erst ganz am Ende hochladen:** Upload nach OneDrive erst nach allen manuellen Änderungen – nie eine Fassung mit
   falschem Namen ablegen (keine Doppelablage).
5. **Dateinamen:** Art, Thema und Absender, z. B. „Rechnung Osteopathie Jonas Vogt“; keine Rechnungsnummern.
   Titel aus der Dokumentüberschrift (ganz oder gekürzt).
6. **Datum:** Bei unterschriebenen Formularen gilt das Unterschriftsdatum; Daten aus Fußzeilen ignorieren.
7. **Papierformat:** Nicht immer auf A4 strecken, sondern die echte Größe erkennen (z. B. kleine Bescheinigungen).
   Fertige PDFs müssen sich in der OneDrive-App öffnen lassen.
8. **Web-App-Standard:** Neue Versionen laden automatisch ohne manuelles Neuladen; Installieren-Button, solange die
   App nicht installiert ist.
9. **Zugangsdaten** nie ausgeben oder committen – das Repository ist **öffentlich**. Die Client-ID ist nicht geheim.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `index.html` | Die komplette App (Oberfläche, Bildverarbeitung, Analyse, PDF, OneDrive) |
| `cv-worker.js` | OpenCV im Hintergrund-Thread |
| `sw.js` | Service Worker; bei jeder Änderung an App-Dateien `SHELL_CACHE` hochzählen, damit das Update ankommt |
| `relay/` | Azure-Funktionen `analyze` und `costs` (`relay.zip` = Paket für WEBSITE_RUN_FROM_PACKAGE) |
| `lib/` | Eigene Kopien von OpenCV, Tesseract, jsPDF und Sprachdaten (`.github/workflows/libs.yml`) |

## Release-Ablauf

- Hosting: **GitHub Pages** aus `main` (Root). Jeder Push auf `main` geht live.
- Vor dem Push kurz sagen, was hochgeht. Commit-Nachrichten auf Deutsch, im Imperativ.
- Änderungen an `relay/` müssen zusätzlich in Azure bereitgestellt werden (neues `relay.zip`) – darauf hinweisen.
- Fehlersuche: Einstellungen → **Protokoll** in der App; der Nutzer kopiert es in den Chat.

## Später

- gpt-4.1-mini wird laut Azure im April 2027 eingestellt – dann Bereitstellung `scan` auf ein Nachfolgemodell umstellen.
