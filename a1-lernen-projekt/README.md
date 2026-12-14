# A1 Lernen – so wird daraus eine APK
1. Auf github.com ein neues Repository anlegen (am besten "Private") und den GANZEN Inhalt dieses Ordners hochladen, auch den versteckten Ordner .github und die Datei debug.keystore.
2. Im Repository auf "Actions" gehen. Der Workflow "APK bauen" startet automatisch (oder "Run workflow" klicken).
3. Nach ein paar Minuten den Lauf öffnen und unten bei "Artifacts" "A1-Lernen-APK" herunterladen. Darin liegt app-debug.apk.
4. APK aufs Handy kopieren und installieren (Installation aus unbekannten Quellen erlauben).

## Updates
- Neue Version: geänderte Dateien (z. B. www/index.html) im selben Repository ersetzen. GitHub baut automatisch eine neue APK mit höherer Versionsnummer.
- Die neue APK einfach über die alte installieren. Deinstallieren ist nicht nötig, dein Lernfortschritt bleibt erhalten.
- Das klappt nur, wenn diese Dinge gleich bleiben: die Datei debug.keystore, die appId "de.a1lernen.app" in capacitor.config.json und dasselbe Repository-Setup.
- Wenn du schon eine frühere Version ohne diesen Schlüssel installiert hast, musst du die einmalig deinstallieren.
