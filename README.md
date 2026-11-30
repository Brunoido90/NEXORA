# NEXORA
Nexora – ein Webbrowser für Windows mit Neon-Design, geschrieben in Rust (WebView2). Mit Tabs, Werbeblocker und experimentellen Chrome-Erweiterungen.

## Nexora 1.5.2 (frühe Version)

- Tabs, private Tabs und Tab-Gruppen
- Lesezeichen mit Import, Verlauf und Downloads
- Werbe- und Trackerblocker nach Domain
- Chrome-Erweiterungen (experimentell)
- Eigene Fensterknöpfe, Neon-Design und Windows-Installer

Installation: Nexora-Setup-1.5.2.exe herunterladen und starten.
Die Datei ist nicht signiert, deshalb kann Windows eine Warnung anzeigen.
Benötigt Windows 10 oder 11 (64 Bit) und Microsoft Edge WebView2.

<img width="1919" height="1028" alt="Nexora" src="https://github.com/user-attachments/assets/a5babd50-c7c3-466b-bf0b-507275d6e42e" />

Nexora-Toolbar mit Beispiel-Tabs

Stand: frühe Version. Es kann Fehler geben, bitte melde sie unter Issues.

Nexora zeigt Webseiten mit Microsoft Edge WebView2 an. Der Browser darum herum ist in Rust geschrieben. Die Oberfläche ist auf Englisch.

Funktionen
Tabs: private Tabs, Tab-Gruppen, geschlossene Tabs wiederherstellen, Sitzung wiederherstellen
Adressleiste: Suche und Vorschläge (DuckDuckGo, Google, Bing, Brave Search, Startpage)
Sammlung: Lesezeichen, Lesezeichenleiste, Import aus HTML, Verlauf, Downloads
Datenschutz: Werbe- und Trackerblocker nach Domain, Browserdaten löschen, Microsoft SmartScreen aktiv
Passwörter: Speichern über WebView2
Erweiterungen (experimentell): aus dem Chrome Web Store oder als ZIP-Datei
Design: dunkle Neon-Oberfläche mit eigenen Fensterknöpfen, Zoom, Vollbild, Entwicklertools
Voraussetzungen
Windows 10 oder 11 (64 Bit)
Microsoft Edge WebView2 Runtime (bei Windows 11 und den meisten Windows-10-PCs schon vorhanden)
Selbst bauen
Installiere Rust.
Installiere die Microsoft C++ Build Tools mit Desktopentwicklung mit C++ und starte den PC neu.
Lade dieses Repository herunter und starte:
Datei	Ergebnis
build.bat	baut und startet target\release\nexora.exe
build-installer.bat	erstellt installer\Output\Nexora-Setup-1.5.2.exe (installiert bei Bedarf Inno Setup mit winget)
Auf GitHub bauen

Die Aktion Build Nexora führt die Kern-Tests aus und baut Programm und Installer. Öffne Actions, wähle einen erfolgreichen Lauf und lade unter Artifacts Nexora-Setup herunter.

Erweiterungen

Öffne eine Erweiterung im Chrome Web Store, klicke auf 🧩 und wähle Install this extension in Nexora. Starte Nexora neu. Über denselben Knopf öffnest du das Fenster und die Einstellungen der Erweiterung.

Erweiterungen können die besuchten Seiten lesen. Installiere nur solche, denen du vertraust.

Tastenkürzel
Tasten	Aktion
Ctrl+T / Ctrl+W	Neuer Tab / Tab schliessen
Ctrl+Shift+T	Geschlossenen Tab wiederherstellen
Ctrl+Shift+N	Neuer privater Tab
Ctrl+Tab / Ctrl+Shift+Tab	Nächster / vorheriger Tab
Ctrl+1 … Ctrl+9	Zu Tab wechseln (9 = letzter)
Ctrl+Shift+G	Tab-Gruppe wechseln
Ctrl+L oder Alt+D	Adressleiste
Ctrl+D / Ctrl+Shift+B	Lesezeichen setzen / Lesezeichenleiste
Ctrl+Shift+O / Ctrl+H / Ctrl+J	Lesezeichen / Verlauf / Downloads
Ctrl+Shift+Delete	Einstellungen (Daten löschen)
Ctrl + / − / 0	Zoom
Alt+Links / Alt+Rechts / Alt+Home	Zurück / vorwärts / Startseite
F5, Ctrl+F, Ctrl+P	Neu laden, suchen, drucken
F11 / F12	Vollbild / Entwicklertools
Bekannte Einschränkungen
Ein Fenster, keine Synchronisierung, keine automatischen Updates.
Der eingebaute Blocker nutzt eine feste Domain-Liste plus eigene Einträge. Er blendet keine leeren Werbeflächen aus, blockiert keine Werbung von der Domain der Seite selbst und funktioniert hinter einem Proxy eventuell nicht.
Erweiterungen sind experimentell. Nicht jede Chrome-Erweiterung läuft mit WebView2. Der Download aus dem Store nutzt eine Adresse, die Google nicht für andere Browser dokumentiert, und Signaturen werden nicht geprüft. Erweiterungen aktualisieren sich nicht selbst und laufen nicht in privaten Tabs.
Gespeicherte Passwörter lassen sich nicht einzeln anzeigen oder löschen.
Importierte Lesezeichen-Ordner werden zu einer Liste zusammengeführt.
Tastenkürzel funktionieren nicht, wenn der Cursor in einem eingebetteten Rahmen ist.
Nur eine Instanz gleichzeitig starten, sonst können Daten überschrieben werden.
Das Programm ist nicht signiert. Windows kann vor einem unbekannten Herausgeber warnen.
Deine Daten

Lesezeichen, Verlauf, Einstellungen und Browserprofil liegen in %APPDATA%\Nexora. Beim Deinstallieren bleibt dieser Ordner erhalten.

Projektstruktur
Pfad	Inhalt
src/app.rs	Fenster, Tabs, Befehle, Downloads
core/	Adressleiste, Speicher, Erweiterungen, interne Seiten
core/assets/	Design von Toolbar und Seiten
assets/	Programm-Icon
installer/	Inno-Setup-Skript
