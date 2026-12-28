# Installation

!!! info "Test im kleinen Kreis"
    Die Testversion geht zuerst an wenige Personen, die den Download-Link direkt bekommen. Hier erscheint der Download für alle, sobald es die App im Microsoft Store gibt. Dann warnt Windows auch nicht mehr davor.

[Als Tester eintragen](https://forms.gle/DAe22y2vE8WhStNR9){ .md-button }

Für Windows 10 und 11 (64 Bit), rund 27 MB. Du brauchst weder ein Benutzerkonto noch Administratorrechte.

!!! warning "Das ist eine Testversion"
    Es können noch Fehler auftreten. Speichere deine Projekte regelmäßig und melde Fehler in der App unter **Hilfe → Fehler melden**.

!!! info "Windows 11: vorher kurz nachsehen"
    Ist bei dir **Smart App Control** eingeschaltet, lässt sich die Testversion noch nicht installieren. Du siehst es unter *Windows-Sicherheit → App- und Browsersteuerung → Smart App Control*. [Mehr dazu](#smart-app-control-blockiert-die-installation)

## So installierst du die App

1. Lade die Datei `Fruchtfolgemanager-Setup.exe` über den Link herunter, den du bekommen hast.
2. Meldet dein Browser, dass die Datei selten heruntergeladen wird, wähle dort „Behalten“.
3. Öffne die Datei. Zeigt Windows „Der Computer wurde durch Windows geschützt“, klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

    ![Windows-Warnung mit dem Link „Weitere Informationen“](images/windows-warnung.png)

4. Folge dem Setup. Danach findest du den Fruchtfolgemanager im Startmenü.

## Warum warnt Windows?

Die App ist noch nicht digital signiert. Windows kennt den Herausgeber deshalb nicht und warnt vorsichtshalber. Eine Fassung im Microsoft Store ohne diese Warnung ist in Vorbereitung.

Installiere nur eine Datei, deren Link du von mir bekommen hast. Der [Quellcode](https://github.com/Laude404/Fruchtfolgemanager) ist öffentlich.

??? info "Prüfsumme vergleichen (für Fortgeschrittene)"
    Zu jeder Version gibt es auf der [Download-Seite bei GitHub](https://github.com/Laude404/Fruchtfolgemanager/releases/latest) eine Datei mit der Endung `.sha256`. Die Prüfsumme deiner Datei zeigt dieser Befehl in PowerShell:

    ```
    Get-FileHash Fruchtfolgemanager-Setup.exe
    ```

## Smart App Control blockiert die Installation

Erscheint diese Meldung, ist auf deinem PC **Smart App Control** eingeschaltet, ein Schutz von Windows 11:

![Meldung: Fehler 4551, eine Anwendungssteuerungsrichtlinie hat diese Datei blockiert](images/smart-app-control.png)

Die Datei ist nicht beschädigt. Der Schutz lässt nur Programme zu, die Windows kennt oder die digital signiert sind. Eine Ausnahme für einzelne Apps bietet Windows nicht an.

Schalte den Schutz dafür bitte nicht ab. Warte lieber auf die Fassung aus dem Microsoft Store. Über [Neuigkeiten per E-Mail](../mitmachen.md) erfährst du, wann es sie gibt.

## Neue Version installieren

Lade die neue Setup-Datei herunter und installiere sie einfach über die alte. Deine Projekte und deine Pflanzenliste bleiben erhalten.

## Deinstallieren

Über *Windows-Einstellungen → Apps → Installierte Apps*. Deine Projekte und deine Pflanzenliste bleiben auf dem PC. Möchtest du auch die Pflanzenliste entfernen, lösche den Ordner `%APPDATA%\FruchtfolgeManager`.

## Wo liegen meine Daten?

| Was | Wo |
|---|---|
| Deine Projekte (`.ffm`) | dort, wo du sie speicherst |
| Deine Pflanzenliste | im Benutzerordner unter `%APPDATA%\FruchtfolgeManager` |

Projekte und Pflanzenliste liegen getrennt vom Programm. Für eine Sicherung kopierst du deine `.ffm`-Dateien und diesen Ordner.
