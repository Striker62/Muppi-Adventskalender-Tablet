# Muppis Hör-Adventskalender

Eigenständiger Adventskalender für Android-Tablets, iPad und PC. **Testversion 0.1.2.**

**Öffnen:** https://striker62.github.io/Muppi-Adventskalender-Tablet/

## Einrichten

1. Die Webseite in Chrome auf Android oder Safari auf dem iPad öffnen.
2. Android: Browsermenü → **App installieren** beziehungsweise **Zum Startbildschirm**.
   iPad: Teilen → **Zum Home-Bildschirm**.
3. Den Kalender über das neue Symbol starten und **Einstellungen** öffnen.
4. Eigene Bilder und Hörspiele über **Bilder und Hörspiele einlesen** auswählen.
   Die Dateien müssen bereits über die Dateiauswahl des Tablets erreichbar sein.
   Bilder und Hörspiele können nacheinander eingelesen werden.
5. Auf die Offline-Bereitschaftsmeldung warten. Danach im Flugmodus neu öffnen
   und eine Geschichte ausprobieren.

Vor dem 1. Dezember können Eltern über **Testmodus** alle Türchen ausprobieren.
Für die normale Verwendung den Testmodus wieder ausschalten.

## Dateinamen

- Bilder: `01 - Der Adventskalender.jpg` bis `24 - Der Weihnachtsabend.jpg`.
- Hörspiele: `Tag 1 - Der Adventskalender.mp3` bis `Tag 24 - Der Weihnachtsabend.mp3`.
- Lange ursprüngliche Namen mit `Tag 1` bis `Tag 24` werden ebenfalls erkannt.
- Hörspiele dürfen alternativ mit `01` bis `24` beginnen.
- Titelsong, Intro und Bonus werden ausgelassen.
- Bilder: JPG, PNG, WebP und GIF. Audio: MP3, M4A, OGG und WAV; die tatsächliche
  Wiedergabe hängt von den unterstützten Formaten des Gerätes ab. MP3 ist empfohlen.
- Eine erneut eingelesene Datei ersetzt die bisherige Datei derselben Art und Nummer.
  Doppelte Nummern innerhalb einer Auswahl werden vor dem Einlesen abgewiesen.

## Funktionen

- 24 datumsabhängige Türchen, Testmodus, Jahresauswahl und gemischte Anordnung.
- Geöffnete Türchen zeigen ihr eigenes Bild als Vorschau; Antippen öffnet die große Ansicht.
- Weihnachtsmotiv mit optionalem Schneefall.
- Eigene Bilder und Hörspiele je Türchen.
- Datum und Titel vorlesen, sobald das Bild geladen ist.
- Abspielen, Pause, Weiterhören, Stoppen, Zeitsprung und Daueranzeige.
- Vorheriges/nächstes verfügbares Türchen und Maus-/Touchbedienung.
- Geöffnete Türchen und Hörpositionen bleiben auf dem jeweiligen Gerät gespeichert.
- Offline-Oberfläche per Service Worker; private Medien in IndexedDB.

## Datenschutz und Speicherung

**Dieses öffentliche Repository enthält keine privaten Hörspiele und keine
Leo-Lausemaus-Bilder.** Ausgewählte Dateien werden ausschließlich im Browser auf
dem jeweiligen Gerät gespeichert. Es gibt keinen Upload, kein Benutzerkonto und
keine eingebundenen Analyse- oder Werbedienste. GitHub stellt die Oberfläche bereit
und erhält die üblichen Webanfragen beim Laden der Seite.

Die Sprachausgabe verwendet die Stimmen des Gerätes beziehungsweise Browsers.
Je nach Stimme kann hierfür ein Dienst des Anbieters genutzt werden. Für eine
Offline-Stimme muss eine geeignete lokale Stimme installiert sein.

Der Browser verwaltet den Speicher. Bei wenig freiem Platz oder beim Löschen der
Websitedaten können Medien und Merkstand verloren gehen. Originaldateien behalten.
Jedes Tablet wird getrennt eingerichtet; es gibt keine Synchronisation.
Für 24 Bilder und Hörspiele im privaten Beispiel sind ungefähr 200 MB nötig.
Falls der Browser automatischen Tonstart blockiert, **Abspielen** antippen.

## Betrieb und Prüfung

Statische HTML/CSS/JavaScript-App, ohne Serverprogramm oder MuPiBox-SDK.
GitHub Pages veröffentlicht `main` aus dem Repository-Stammverzeichnis.
Die relative Pfadauflösung unterstützt den Projekt-Unterordner von GitHub Pages.
Zum lokalen Prüfen muss die App über localhost statt über `file://` geöffnet werden.

Automatisch geprüft: JavaScript-Syntax, Dateinummern, Titelsong-Ausschluss,
Kalenderfreigaben, Mischung, Vorlesetext und Zuordnung der Hörpositionen.
Tests auf echten Android- und iPad-Geräten stehen noch aus.

## Grafiken

Das Muppi-Cover und Weihnachtsmotiv stammen aus der gemeinsam entwickelten
Countdown-App für MuPiBox. Private Medien sind selbst bereitzustellen.

## Türchen zurücksetzen

In den Einstellungen **Alle Türchen zurücksetzen** wählen und bestätigen. Nur die geöffneten Türchen des gespeicherten Kalenderjahres werden geschlossen. Bilder, Hörspiele und Hörpositionen bleiben erhalten; bereits freigegebene Tage können erneut geöffnet werden.
