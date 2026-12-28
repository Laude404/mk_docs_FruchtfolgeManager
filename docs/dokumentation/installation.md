# Installation

[Testversion 0.1.0 herunterladen](https://github.com/Laude404/Fruchtfolgemanager/releases/latest/download/Fruchtfolgemanager-Setup.exe){ .md-button .md-button--primary }

Für Windows 10 und 11 (64 Bit), rund 27 MB. Du brauchst weder ein Benutzerkonto noch Administratorrechte.

!!! warning "Das ist eine Testversion"
    Es können noch Fehler auftreten. Speichere deine Projekte regelmäßig und melde Fehler in der App unter **Hilfe → Fehler melden**.

## So installierst du die App

1. Lade die Datei `Fruchtfolgemanager-Setup.exe` herunter.
2. Meldet dein Browser, dass die Datei selten heruntergeladen wird, wähle dort „Behalten“.
3. Öffne die Datei. Zeigt Windows „Der Computer wurde durch Windows geschützt“, klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.
4. Folge dem Setup. Danach findest du den Fruchtfolgemanager im Startmenü.

## Warum warnt Windows?

Die App ist noch nicht digital signiert. Windows kennt den Herausgeber deshalb nicht und warnt vorsichtshalber. Eine kostenlose Signatur für Open-Source-Projekte ist geplant.

Lade die App nur über diese Seite herunter. Der [Quellcode](https://github.com/Laude404/Fruchtfolgemanager) ist öffentlich.

??? info "Prüfsumme vergleichen (für Fortgeschrittene)"
    Zu jeder Version gibt es auf der [Download-Seite bei GitHub](https://github.com/Laude404/Fruchtfolgemanager/releases/latest) eine Datei mit der Endung `.sha256`. Die Prüfsumme deiner Datei zeigt dieser Befehl in PowerShell:

    ```
    Get-FileHash Fruchtfolgemanager-Setup.exe
    ```

## Smart App Control blockiert die Installation

Auf manchen PCs mit Windows 11 ist **Smart App Control** eingeschaltet. Dann lässt sich die Testversion nicht installieren, und es gibt keinen Knopf zum Fortfahren. Eine Ausnahme für einzelne Apps bietet Windows nicht an.

Schalte den Schutz dafür bitte nicht ab. Warte lieber auf die signierte Version. Über [Neuigkeiten per E-Mail](../mitmachen.md) erfährst du, wann es sie gibt.

Ob er bei dir an ist, siehst du unter *Windows-Sicherheit → App- und Browsersteuerung → Smart App Control*.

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
