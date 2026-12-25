# LifePlanner – Installation

## Was enthalten ist
- index.html: vollständige App
- manifest.webmanifest und icon.svg: App-Name und Symbol
- sw.js: Offline-Cache

## Wichtig
Die App speichert deine Daten lokal im Browser auf diesem Gerät. Sie werden nicht automatisch zwischen Geräten synchronisiert. Nutze unter „Mehr“ regelmäßig „Daten exportieren“, um eine Sicherung zu speichern.

## Auf dem Handy installieren
Eine installierbare PWA muss über eine HTTPS-Adresse bereitgestellt werden (oder lokal über localhost laufen). Das ZIP allein kann nicht direkt als App installiert werden.

Ein einfacher Weg:
1. Entpacke diesen Ordner auf einem Computer.
2. Lade die vier Dateien in ein neues öffentliches GitHub-Repository hoch.
3. Aktiviere in GitHub unter Settings → Pages die Veröffentlichung des main-Branches aus dem Root-Verzeichnis.
4. Öffne die angezeigte HTTPS-Adresse auf deinem Handy.

iPhone (Safari): Teilen → Zum Home-Bildschirm.
Android (Chrome): Menü ⋮ → App installieren bzw. Zum Startbildschirm hinzufügen.

Du kannst die App auch einfach über index.html im Browser testen; Installieren und Offline-Funktionen benötigen jedoch HTTPS.
