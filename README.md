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

### Welche Version brauche ich?

- **Musikhelfer** ist die normale Version für das Bearbeiten von Musik. Sie enthält keinen MCP-Server.
- **[Musikhelfer MCP herunterladen](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest/download/Musikhelfer-MCP-Setup.exe)** ist die optionale Version für die Verbindung mit einem KI-Assistenten. Öffne dafür **Musikhelfer-MCP-Setup.exe**.

Du kannst beide Versionen installieren. Sie verwenden dieselben Musikprojekte. Schließe eine Version, bevor du die andere öffnest. Über **Updates** erhältst du jeweils die passende Ausgabe.

### MCP einschalten

Starte **Musikhelfer MCP** und öffne das gewünschte Projekt. Klicke unten auf **MCP: Aus**. Wähle **Nur lesen** für die Liedliste und die letzten Einträge im Speicherprotokoll. Wähle **Bearbeiten** nur, wenn der Assistent auch Titel ändern, Musik abspielen und MP3s oder PDFs im Projekt ersetzen darf. Die Freigabe gilt für Programme unter deinem Windows-Konto. Das Protokoll kann Dateipfade enthalten.

Verbinde danach den MCP-Client. Mit **Aus** oder beim Schließen endet die Verbindung. Beim nächsten Start ist MCP wieder aus. Bereits begonnene Exporte können fertiggestellt werden.

Für die Einrichtung findest du **MCP.txt** und **Musikhelfer-Bridge.exe** im Installationsordner `%LOCALAPPDATA%\Programs\Musikhelfer-MCP`. Die Brücke verwendet stdio. Sie startet Musikhelfer nicht. Es kann jeweils ein Client verbunden sein.

## Erstes Projekt

Wähle oben im Programm eine der beiden Musikquellen.

| Deine Musik kommt aus … | So geht es weiter |
| --- | --- |
| iTunes | Klicke auf **+ iTunes-Playlist**. Tippe einen Teil des Namens in das Suchfeld ein und doppelklicke auf die gewünschte Liste. Musikhelfer übernimmt die Reihenfolge aus iTunes. |
| einem Windows-Ordner | Klicke auf **+ MP3-Ordner**. Wähle den Ordner, in dem die vollständigen MP3-Dateien liegen. |

Gib dem Projekt einen Namen, zum Beispiel **Tanzabend im Mai**, und klicke auf **Projekt anlegen**. Musikhelfer kopiert die Lieder einmal in das Projekt. Du kannst anschließend unabhängig von iTunes weiterarbeiten.

> Wenn du ein bestehendes Projekt fortsetzen möchtest, benutze **Projekt öffnen**. Ein erneuter Import legt ein weiteres Projekt an.

## Farben ändern

Unten rechts kannst du über „Farben“ zwischen Petrol, Blau und Beere wählen. Die Farbe ändert sich sofort und bleibt beim nächsten Start erhalten. Die orange Linie zeigt immer den Beginn der Blende, die rote das Liedende.

## Lieder bearbeiten

In einem neuen Projekt läuft jedes Lied zunächst in voller Länge und ohne Ausblendung. Falls Musikhelfer fragt, ob du frühere Einstellungen übernehmen möchtest, wähle dafür „Nein“. Bereits gespeicherte Projekte behalten ihre Einstellungen.

Klicke in der Liste auf den **Liednamen**. Oben siehst du die Tonkurve dieses Lieds. Die Kästchen links sind für die Mehrfachauswahl.

### Das Ende mit der Maus einstellen

- **Grün** ist der Teil, der in normaler Lautstärke bleibt.
- **Orange** markiert den Beginn des Ausblendens. Ziehe den oberen Griff, um die Blende länger oder kürzer zu machen. Das Ende bleibt stehen.
- **Rot** markiert das Liedende. Ziehe den unteren Griff. Die orange Markierung wandert mit, damit die Blende gleich lang bleibt, soweit Platz ist.
- **Grau** zeigt den Teil, der beim Speichern wegfällt. Du kannst ihn trotzdem anhören.

### Nach Gehör schneiden

1. Drücke **Start** oder klicke in die Tonkurve. Der dunkle Strich zeigt, wo du gerade bist.
2. Drücke **Pause**, sobald das Lied enden soll. Der Strich bleibt stehen. Klicke bei Bedarf etwas weiter links oder rechts in die Kurve. Während der Pause bleibt es dabei still.
3. Klicke auf **Hier beenden**. Die rote Linie springt an den Strich. Die Blende bleibt so lang wie vorher, sofern genug Platz ist.
4. Klicke etwas früher in die Kurve und dann auf **Blende hier beginnen**. Die orange Linie rückt an diese Stelle. Das geht vor dem roten Ende, wenn dieses im Lied liegt.
5. Drücke **Ende anhören**. Mit **Wiederholen** hörst du den Schluss mehrmals. **Stopp** setzt den Strich an den Anfang.

**Weiter** spielt ab der pausierten Stelle. Mit **−5 s** und **+5 s** springst du fünf Sekunden. Du kannst den dunklen Strich auch mit der Maus ziehen. **Schnittbereich** vergrößert die Stelle rund um die Blende.

Der Knopf **Bearbeitet → Original** wechselt zum vollständigen Lied im ursprünglichen Tempo. Klicke auf **Original → Bearbeitet**, um zurückzuwechseln. Beim ersten Vergleich kann das Laden kurz dauern. Die Zeit in der Kurve bezieht sich immer auf die bearbeitete Fassung. **Ende anhören** wechselt ebenfalls zur Bearbeitung. Ein Klick im grauen Bereich lässt dich den abgeschnittenen Teil prüfen.

**Tastatur** – Außerhalb der Eingabefelder startet und pausiert die Leertaste. Die Pfeiltasten links und rechts springen eine Sekunde, mit Umschalt fünf Sekunden. **B** setzt den Blendenbeginn, **E** das Ende. **Strg + Z** macht die letzte Änderung rückgängig.

Mit **+** und **−** vergrößerst oder verkleinerst du den Ausschnitt am Liedende. Mit dem Mausrad zoomst du an der Stelle unter dem Mauszeiger. Ziehe die vergrößerte Kurve seitlich, um den Ausschnitt zu verschieben. **Gesamt** zeigt wieder das ganze Lied.

### Beispiel für 2 Minuten und 10 Sekunden

| Einstellung | Eingabe |
| --- | --- |
| Liedende | 02:10,000 |
| Ausblenddauer | 00:10,000 |
| Ausblenden ab | Ergibt sich automatisch als 02:00,000 |
| Tempo (%) | 0 |

Tippe einen Wert ein und drücke die Eingabetaste. Es reichen auch Sekunden, zum Beispiel **130,5** für 2 Minuten und 10,5 Sekunden. Die Felder und die beiden Griffe passen sich aneinander an. Mit den Pfeiltasten änderst du die Zeit um eine Sekunde, mit Umschalt um eine Zehntelsekunde und mit Strg um eine Millisekunde.

Bei **0 %** bleibt die Geschwindigkeit gleich. **+10 %** macht das Lied schneller, **−10 %** langsamer. Die Tonhöhe bleibt weitgehend erhalten. Die Zeiten beziehen sich auf das geänderte Tempo. Wenn das Lied früher endet als eingestellt, läuft es ohne zusätzliche Blende bis zum eigenen Ende. Ziehe die rote Linie nach links, wenn es vorher ausblenden soll.

### Mehrere Lieder gleichzeitig bearbeiten

1. Klicke auf den Namen des Lieds, dessen Einstellungen du verwenden möchtest. Stelle Zeiten und Tempo ein.
2. Setze links Häkchen bei den Liedern, die diese Einstellungen bekommen sollen. **Alle auswählen** markiert die gesamte Liste. Das angezeigte Lied bleibt die Vorlage.
3. Wähle unter der Liste, was übernommen wird. Für eine gemeinsame Länge mit individuellen Geschwindigkeiten markiere **Ende** und **Blende** und lass **Tempo** frei.
4. Klicke auf **Auf Auswahl anwenden** und bestätige. Wenn eine Blende nicht in die gewünschte Spielzeit passt, wird dieses Lied übersprungen.
5. Mit **Auswahl speichern** erzeugst du die fertigen MP3s für die angekreuzten Lieder. **Auswahl aufheben** entfernt die Häkchen.

**Rückgängig** nimmt die letzte Zeit- oder Tempoänderung, eine Übertragung oder eine Verschiebung zurück. Schon gespeicherte MP3s ändern sich erst, wenn du sie erneut speicherst.

Um die Reihenfolge zu ändern, ziehe einen Liednamen mit gedrückter linker Maustaste an den gewünschten Platz oder benutze **Hoch** und **Runter**.

### Titel und Tanzangaben

Rechts neben der Liedliste kannst du die Angaben für das ausgewählte Lied ändern oder leeren.

| Feld | Übernahme aus iTunes | Beispiel |
| --- | --- | --- |
| Titel | Titel | Abend am See |
| Tanzstil | Genre | Cha-Cha-Cha |
| Linedance-Tanz | Gruppierung | Side by Side |

Tippe einen eigenen Begriff ein oder wähle über den Pfeil einen bereits verwendeten aus. Die Angaben werden beim Speichern in die bearbeiteten MP3-Dateien geschrieben.

## Speichern

**Das Projekt merkt sich deine Einstellungen automatisch.** Zum Erstellen der fertigen Musikdateien ist ein zusätzlicher Klick nötig.

- **Lied speichern** erstellt oder ersetzt die bearbeitete MP3 des ausgewählten Liedes.
- **Auswahl speichern** aktualisiert die MP3s mit Häkchen.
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

Beim nächsten Start öffnet Musikhelfer das zuletzt bearbeitete Projekt mit der bisherigen Auswahl. Projekte aus Version 3 kannst du direkt öffnen. Verwende danach Version 4 oder neuer, damit Millisekunden und Häkchen erhalten bleiben. Für ein anderes Projekt klicke auf **Projekt öffnen** und wähle dessen **Projekt.xml** aus.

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

Wenn das Speichern nicht klappt, klicke unten rechts auf „Protokoll“. Die neuesten Einträge stehen ganz unten. Suche nach „FEHLER“. Dort siehst du, bei welchem Lied und bei welchem Schritt das Problem aufgetreten ist. Das Protokoll bleibt auf deinem Computer. Es enthält Dateinamen und Ordnerpfade. Prüfe diese Angaben, bevor du einen Ausschnitt weitergibst.

| Was passiert? | Was kannst du tun? |
| --- | --- |
| Die iTunes-Liste fehlt. | Prüfe in iTunes, ob die XML-Datei der Mediathek für andere Programme freigegeben ist. Wähle bei Nachfrage die Datei **iTunes Music Library.xml**. Die zugehörigen Musikdateien müssen auf dem Computer verfügbar sein. |
| Meine Änderungen sind in der Musik noch nicht zu hören. | Klicke auf **Lied speichern** oder **Alle speichern** und öffne anschließend die Datei aus **Bearbeitet**. |
| Ein Lied konnte nicht gespeichert werden. | Schließe das Lied im Musikprogramm. Lies die Meldung in der Hinweisdatei im Ordner **Bearbeitet** und versuche es erneut. |
| Die PDF lässt sich nicht aktualisieren. | Schließe die bisherige PDF in allen Fenstern und klicke erneut auf **PDF erstellen & drucken**. |
| Die Updateprüfung funktioniert nicht. | Öffne die [aktuelle Versionsseite](https://github.com/SirJonasM/Musikhelfer-Downloads/releases/latest) und lade dort **Musikhelfer-Setup.exe** herunter. |
