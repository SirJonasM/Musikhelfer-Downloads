# Musikhelfer für Windows

Mit Musikhelfer bereitest du Musik für Tanzkurse und Workshops vor. Du kannst die Reihenfolge festlegen, Lieder kürzen, das Tempo anpassen und eine Tanzliste ausdrucken. **Deine Originale und iTunes bleiben unverändert.**

**[Musikhelfer für Windows herunterladen](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest/download/Musikhelfer-Setup.exe)** · [Versionshinweise](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest)

Für Windows 10 und 11 (64 Bit) mit .NET Framework 4.8. Für Download und Updates brauchst du kein GitHub-Konto.

[Installieren](#installieren) · [Erstes Projekt](#erstes-projekt) · [Lieder bearbeiten](#lieder-bearbeiten) · [Speichern](#speichern) · [Drucken](#drucken) · [Updates](#updates) · [Hilfe](#hilfe)

## Installieren

1. Klicke oben auf **Musikhelfer für Windows herunterladen**.
2. Öffne den Ordner **Downloads** und doppelklicke auf **Musikhelfer-Setup.exe**.
3. Folge den Schritten im Fenster. Die Installation richtet Musikhelfer für dein Windows-Konto ein.
4. Öffne Musikhelfer über den Desktop oder das Startmenü.

Die Installationsdatei ist nicht digital signiert. Windows kann deshalb einen unbekannten Herausgeber anzeigen. Auf der [Versionsseite](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest) findest du die aktuelle Versionsnummer und die Prüfsumme der Datei.

## Erstes Projekt

Wähle oben im Programm eine der beiden Musikquellen.

| Deine Musik kommt aus … | So geht es weiter |
| --- | --- |
| iTunes | Klicke auf **+ iTunes-Playlist**. Tippe einen Teil des Namens in das Suchfeld ein und doppelklicke auf die gewünschte Liste. Musikhelfer übernimmt die Reihenfolge aus iTunes. |
| einem Windows-Ordner | Klicke auf **+ MP3-Ordner**. Wähle den Ordner, in dem die vollständigen MP3-Dateien liegen. |

Gib dem Projekt einen Namen, zum Beispiel **Tanzabend im Mai**, und klicke auf **Projekt anlegen**. Musikhelfer kopiert die Lieder einmal in das Projekt. Du kannst anschließend unabhängig von iTunes weiterarbeiten.

> Wenn du ein bestehendes Projekt fortsetzen möchtest, benutze **Projekt öffnen**. Ein erneuter Import legt ein weiteres Projekt an.

## Lieder bearbeiten

Wähle links ein Lied. Rechts stellst du die Zeiten und das Tempo ein.

### Beispiel für ein Lied von 2 Minuten und 10 Sekunden

| Einstellung | Eingabe |
| --- | --- |
| Höchstdauer | 2 Minuten und 10 Sekunden |
| Ausblenden | 10 Sekunden |
| Tempo ändern | 0 % |

Das Lied spielt zwei Minuten lang in normaler Lautstärke. Danach wird es zehn Sekunden lang leiser und endet bei **2:10**. Klicke auf **Ende anhören**, um den Übergang zu prüfen. Mit **Original** hörst du einen Ausschnitt zum Vergleich. **Stopp** beendet die Hörprobe.

- **Tempo** – Bei 0 % bleibt die Geschwindigkeit gleich. +10 % macht das Lied schneller, −10 % langsamer. Die Tonhöhe bleibt weitgehend erhalten.
- **Kurze Lieder** – Endet das Lied beim gewählten Tempo vor der Höchstdauer, spielt es bis zum eigenen Ende ohne zusätzliches Ausblenden.
- **Mehrere Lieder** – Wenn alle dieselben Einstellungen bekommen sollen, klicke auf **Zeiten und Tempo für alle übernehmen**. Passe danach einzelne Lieder an. Die Schaltfläche ersetzt zuvor eingestellte Einzelzeiten und Tempi.
- **Reihenfolge** – Ziehe ein Lied mit gedrückter linker Maustaste an seinen Platz oder benutze **Hoch** und **Runter**.

### Titel und Tanzangaben

Unter der Liedliste kannst du die Angaben für das ausgewählte Lied ändern oder leeren.

| Feld | Übernahme aus iTunes | Beispiel |
| --- | --- | --- |
| Titel | Titel | Abend am See |
| Tanzstil | Genre | Cha-Cha-Cha |
| Linedance-Tanz | Gruppierung | Side by Side |

Tippe einen eigenen Begriff ein oder wähle über den Pfeil einen bereits verwendeten aus. Die Angaben werden beim Speichern in die bearbeiteten MP3-Dateien geschrieben.

## Speichern

**Das Projekt merkt sich deine Einstellungen automatisch.** Zum Erstellen der fertigen Musikdateien ist ein zusätzlicher Klick nötig.

- **Lied speichern** erstellt oder ersetzt die bearbeitete MP3 des ausgewählten Liedes.
- **Alle speichern** erstellt oder aktualisiert die gesamte Liste. Die Nummern in den Dateinamen entsprechen der Reihenfolge im Projekt.
- **Zum Ordner** öffnet den Projektordner. Die fertige Musik liegt unter **Bearbeitet**.

So sieht ein Projekt nach dem Speichern und dem PDF-Export aus.

```text
Musik
└── Musikprojekte
    └── Tanzabend im Mai
        ├── Original
        ├── Bearbeitet
        │   ├── 01 - Abend am See.mp3
        │   ├── 02 - Sommernacht.mp3
        │   └── Reihenfolge.m3u8
        ├── Projekt.xml
        └── Tanzabend im Mai.pdf
```

**Für den Kurs** kannst du den ganzen Ordner **Bearbeitet** auf einen USB-Stick kopieren. Die Datei **Reihenfolge.m3u8** spielt die Lieder in unterstützten Musikprogrammen in der vorgesehenen Reihenfolge ab.

**Für eine Sicherung** kopiere den gesamten Projektordner einschließlich **Original** und **Projekt.xml**. Benenne die Dateien im Projekt bitte nicht von Hand um.

Beim nächsten Start öffnet Musikhelfer das zuletzt bearbeitete Projekt wieder. Für ein anderes Projekt klicke auf **Projekt öffnen** und wähle dessen **Projekt.xml** aus.

## Drucken

1. Prüfe die Reihenfolge und die Tanzangaben im Projekt.
2. Klicke auf **PDF erstellen & drucken**. Die PDF wird direkt im Projektordner gespeichert und öffnet sich zur Vorschau.
3. Drücke in der Vorschau **Strg + P**, wähle den Drucker und klicke auf **Drucken**.

Die Liste enthält Nummer, Titel, Tanzstil und Linedance-Tanz. Pro A4-Seite passen bis zu 30 Lieder in Schriftgröße 12. Lange Texte können mehr Platz benötigen. Nach Änderungen schließe die Vorschau und erstelle die PDF erneut. Dafür musst du die MP3-Dateien nicht neu speichern.

## Updates

1. Klicke in Musikhelfer auf **Updates**. Ein Internetzugang ist dafür erforderlich.
2. Ist eine neuere Version verfügbar, bestätige den Download.
3. Schließe Musikhelfer und öffne die heruntergeladene **Musikhelfer-Setup.exe**.
4. Starte Musikhelfer wieder über den Desktop oder das Startmenü.

Du musst die vorherige Version nicht deinstallieren. Deine Projekte bleiben erhalten. Falls du eine ältere Ausgabe ohne Update-Knopf benutzt, verwende den [direkten Download](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest/download/Musikhelfer-Setup.exe).

## Hilfe

| Was passiert? | Was kannst du tun? |
| --- | --- |
| Die iTunes-Liste fehlt. | Prüfe in iTunes, ob die XML-Datei der Mediathek für andere Programme freigegeben ist. Wähle bei Nachfrage die Datei **iTunes Music Library.xml**. Die zugehörigen Musikdateien müssen auf dem Computer verfügbar sein. |
| Meine Änderungen sind in der Musik noch nicht zu hören. | Klicke auf **Lied speichern** oder **Alle speichern** und öffne anschließend die Datei aus **Bearbeitet**. |
| Ein Lied konnte nicht gespeichert werden. | Schließe das Lied im Musikprogramm. Lies die Meldung in der Hinweisdatei im Ordner **Bearbeitet** und versuche es erneut. |
| Die PDF lässt sich nicht aktualisieren. | Schließe die bisherige PDF in allen Fenstern und klicke erneut auf **PDF erstellen & drucken**. |
| Die Updateprüfung funktioniert nicht. | Öffne die [aktuelle Versionsseite](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest) und lade dort **Musikhelfer-Setup.exe** herunter. |
