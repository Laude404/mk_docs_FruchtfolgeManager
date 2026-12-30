# Installation

Für Windows 10 und 11 (64 Bit), kostenlos. Die Testversion gibt es im Microsoft Store, zuerst nur für eingetragene Tester.

[Testversion im Microsoft Store öffnen](https://apps.microsoft.com/detail/restricted/9PGS8CXXPGQ8){ .md-button .md-button--primary }
[Als Tester eintragen](https://forms.gle/DAe22y2vE8WhStNR9){ .md-button }

!!! info "Nur für eingetragene Tester"
    Der Store zeigt die App nur, wenn du mit dem Microsoft-Konto angemeldet bist, dessen E-Mail-Adresse ich freigeschaltet habe. Bist du noch nicht dabei, trag dich als Tester ein. Ich melde mich dann bei dir.

!!! warning "Das ist eine Testversion"
    Es können noch Fehler auftreten. Speichere deine Projekte regelmäßig und melde Fehler in der App unter **Hilfe → Fehler melden**.

## So installierst du die App

1. Melde dich im Microsoft Store mit deinem privaten Microsoft-Konto an. Geschäfts- und Schulkonten funktionieren für den Test nicht.
2. Klicke oben auf **Testversion im Microsoft Store öffnen** und melde dich auch im Browser an, falls du danach gefragt wirst.
3. Installiere die App. Danach findest du den Fruchtfolgemanager im Startmenü.

## Der Store zeigt die App nicht an

- Prüfe, ob du mit der freigeschalteten Adresse angemeldet bist, im Browser und in der Store-App.
- Eine neue Freischaltung kann bis zu 30 Minuten dauern.
- Hat dein Microsoft-Konto eine andere Adresse, schreibe mir an **fruchtfolge.manager@gmail.com**.

## Neue Version installieren

Der Store aktualisiert die App normalerweise von selbst. Du kannst dort auch von Hand nach Updates suchen. Deine Projekte und deine Pflanzenliste bleiben erhalten.

## Deinstallieren

Über *Windows-Einstellungen → Apps → Installierte Apps*. Deine Projekte bleiben auf dem PC. Deine Pflanzenliste und die Einstellungen können dabei gelöscht werden.

## Wo liegen meine Daten?

| Was | Wo |
|---|---|
| Deine Projekte (`.ffm`) | dort, wo du sie speicherst |
| Deine Pflanzenliste | im eigenen Speicherbereich der App, den Windows verwaltet |

Für eine Sicherung kopierst du deine `.ffm`-Dateien.

## Installation mit der Setup-Datei

Dieser Abschnitt gilt nur, wenn du die Setup-Datei direkt von mir bekommen hast. Bei der Fassung aus dem Microsoft Store brauchst du ihn nicht.

1. Lade die Datei `Fruchtfolgemanager-Setup.exe` über den Link herunter, den du bekommen hast.
2. Meldet dein Browser, dass die Datei selten heruntergeladen wird, wähle dort „Behalten“.
3. Öffne die Datei. Zeigt Windows „Der Computer wurde durch Windows geschützt“, klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

    ![Windows-Warnung mit dem Link „Weitere Informationen“](images/windows-warnung.png)

4. Folge dem Setup. Danach findest du den Fruchtfolgemanager im Startmenü.

### Warum warnt Windows?

Die App ist noch nicht digital signiert. Windows kennt den Herausgeber deshalb nicht und warnt vorsichtshalber. Die Fassung aus dem Microsoft Store ist von Microsoft signiert.

Installiere nur eine Datei, deren Link du von mir bekommen hast. Der [Quellcode](https://github.com/Laude404/Fruchtfolgemanager) ist öffentlich.

??? info "Prüfsumme vergleichen (für Fortgeschrittene)"
    Zu jeder Version gibt es auf der [Download-Seite bei GitHub](https://github.com/Laude404/Fruchtfolgemanager/releases/latest) eine Datei mit der Endung `.sha256`. Die Prüfsumme deiner Datei zeigt dieser Befehl in PowerShell:

    ```
    Get-FileHash Fruchtfolgemanager-Setup.exe
    ```

### Smart App Control blockiert die Installation

Erscheint diese Meldung, ist auf deinem PC **Smart App Control** eingeschaltet, ein Schutz von Windows 11:

![Meldung: Fehler 4551, eine Anwendungssteuerungsrichtlinie hat diese Datei blockiert](images/smart-app-control.png)

Die Datei ist nicht beschädigt. Der Schutz lässt nur Programme zu, die Windows kennt oder die digital signiert sind. Eine Ausnahme für einzelne Apps bietet Windows nicht an.

Schalte den Schutz dafür bitte nicht ab. Nimm lieber die Fassung aus dem Microsoft Store.

### Update, Deinstallation und Daten

Eine neue Setup-Datei installierst du einfach über die alte. Deine Pflanzenliste liegt im Ordner `%APPDATA%\FruchtfolgeManager`. Sie bleibt beim Deinstallieren erhalten. Möchtest du sie auch entfernen, lösche diesen Ordner.
