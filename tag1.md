# Tag 1 – 11.12.2026

## Was habe ich gelernt?

- Ich habe das GitHub-Repository **Tagebuch** angelegt, um darin die Hausaufgabe M2.3.1 (7-Tage-Entwicklertagebuch) zu führen.
- Ich hatte einen Termin mit Jan.
- Ich habe gelernt, wie mein Computer und GitHub miteinander verbunden werden: Mit `git clone` wird das Repository einmalig in einen lokalen Ordner geholt, danach geht es mit `git push` (Computer → GitHub) und `git pull` (GitHub → Computer) in beide Richtungen.
- Unterschied zwischen **Classic Token** (gilt für alle meine Repositories) und **Fine-grained Token** (gilt nur für ausgewählte Repositories).

## Welches Problem hatte ich?

Beim Klonen des Repositorys auf meinen Mac (`git clone`) kam die Fehlermeldung
`403 – Write access to repository not granted`.
Auf meinem Mac war noch ein alter GitHub-Login gespeichert, der keinen Zugriff auf dieses Repository hatte.

## Wie habe ich es gelöst?

1. Einen neuen Token auf GitHub erstellt, der nur für das Repository **Tagebuch** gilt.
2. Den alten, gespeicherten GitHub-Login auf dem Mac gelöscht (`git credential reject`).
3. Das Repository noch einmal geklont und dabei den neuen Token als Passwort eingegeben.

Danach hat die Verbindung funktioniert und ich konnte diesen ersten Eintrag pushen.
