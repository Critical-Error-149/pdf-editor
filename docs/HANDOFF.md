# Handoff – PDF Editor

Stand für die nächste Sitzung. **Dieses Repository ist öffentlich** – hier keine persönlichen Daten eintragen.
Weicht dieses Dokument vom Code ab, gilt der Code.

## 1. Ziel

Windows-PDF-Editor für Stift, Touch und Maus (Hauptgerät: Surface Pro 9, 2880 × 1920, 120 Hz, 200 % Skalierung).
Python, PySide6 (Qt), PyMuPDF. Kostenlos, freie Software (AGPL-3.0-or-later, wegen PyMuPDF/MuPDF).
Funktionen und Aufbau (Datei für Datei) stehen in `README.md`. Eine `docs/PLAN.md` gibt es nicht; das Projekt wächst
nach Einzelwünschen des Nutzers.

## 2. Stand

- **Datum:** 30.12.2026 · **Branch:** `main` (in diesem Projekt wird direkt auf `main` gearbeitet)
- **Letzter Code-Commit:** `c238017` „Version 0.2.10“ – gebaut und am 01.12.2026 als Release `v0.2.10` veröffentlicht
- **Fertig:** alles, was der Nutzer bisher beauftragt hat. **Angefangen:** nichts.
- „Neu“ in `CHANGELOG.md` ist leer: Seit 0.2.10 gibt es keine unveröffentlichten Änderungen am Programm.

Zuletzt gebaut (neueste zuerst):

| Commit | Inhalt |
|---|---|
| `021592e` | Suche: Trefferzahl, ▲/▼, Umschalt+Enter, Pfeiltasten, Esc |
| `72db665` | Fehler nach dem Schließen eines Tabs (Zeitgeber in `media.py`) |
| `4ac57d7`, `a5a23be` | Updates/Downloads aus den Releases statt aus dem Gist; Gist nur noch Brücke |
| `5942a5c` | „Diese Version überspringen“ im Update-Fenster |
| `aeba658` | Stift im Maus-Werkzeug ziehen: automatisch zum letzten Stift/Marker |
| `e84a8f6`, `3457ba0` | Striche als Dreiecke auf der Grafikkarte (`ink_layer.py`); Gekritzel-Fehler behoben |
| `5318b62` | Scanseiten als Textur (`scan_pages.py`) |
| `ea41a77` | Kachel-Atlas und wiederverwendete Seitenebene (`gpu_view.py`) |
| `1f8d348` | Installer (Inno Setup), restlose Deinstallation, Selbst-Update der installierten Version |

## 3. Nachweislich funktioniert

Die Tests waren Wegwerf-Skripte außerhalb des Repos (siehe „Offene Probleme“). Ergebnisse mit getestetem Stand:

| Was | Ergebnis | Stand |
|---|---|---|
| Selbsttest der gebauten .exe (`build.py`: Version, Grafikkarte, Medien) | bestanden | 0.2.10 |
| Update wird angeboten: 0.2.9 über das Release, 0.2.8 über den Gist | beide bekommen 0.2.10 | live, 01.12.2026 |
| Download von Setup und ZIP durch Qt mit Prüfsumme | 5/5 | live, 0.2.9 |
| Suche (echte Tastendrücke) | 18/18 | `021592e` |
| Tab schließen, Medien-Zeitgeber (Fehler vorher nachgestellt) | behoben | `72db665` |
| Version überspringen | 7/7 | `5942a5c` |
| Stift im Maus-Werkzeug (künstliche Stift-Ereignisse) | 9/9 | `aeba658` |
| Durchkritzeln, mit und ohne Grafikkarten-Striche | je 7/7, vom Nutzer bestätigt | `3457ba0` |
| Grafikkarten-Striche / Scanseiten / Seitenebene | 17/17, 15/15, 8/8 | `3457ba0` |
| Installer: installieren, normal/restlos deinstallieren, PDFs bleiben | 14/14 | `1f8d348` |
| Stilles Setup-Update 0.2.7 → 0.2.9 über das Hilfsskript | 14/14 | `1f8d348` |

Bildvergleich mit der alten Darstellung: Vektorseiten ohne Striche pixelgleich; Scans und Striche weichen nur an
Kantenpixeln ab. Messwerte beim Scrollen (Bilder/s, vorher → nachher): Vorlesungsskript 77 → 111, Scan-Buch 17 → 93,
726-MB-Fachbuch 78 → 78.

**Nicht getestet:**
- Stift-Automatik mit echtem Stift (Schwelle Tippen/Ziehen: `PEN_DRAW_SLOP = 4` Pixel in `page_view.py`)
- „Jetzt aktualisieren“ komplett in einer echten installierten .exe; geprüft sind nur die Einzelteile
- Installation „für alle Benutzer“, Installer bei 100 % Skalierung

## 4. Nächster Schritt

Es ist nichts beauftragt. Zuerst den Nutzer fragen, was als Nächstes kommt. Vorschläge in sinnvoller Reihenfolge:

1. **Testskripte ins Repo retten** (Vorschlag, noch nicht freigegeben): Skripte aus dem Sitzungsverlauf holen (siehe
   Abschnitt 5), unter `tests/` ablegen, feste Pfade durch eine Umgebungsvariable für den Testdatei-Ordner ersetzen,
   persönliche Angaben entfernen. Fertig, wenn `py -3 tests/ink_test.py` wieder `17/17` meldet. Lohnt sich vor Punkt 2.
2. **Experiment „GPU-Shader-Ebenen“** (vom Nutzer gewünscht, auf später verschoben): Seiteninhalt nach dem Vorbild von
   GPUI (Zed-Editor) direkt auf der Grafikkarte zeichnen statt von MuPDF rastern lassen. In einem **eigenen Branch**,
   zuerst messen. Kandidaten: Text über einen Glyphen-Atlas, einfache Vektorpfade. Risiko: Darstellungstreue bei
   Verläufen, Transparenzgruppen, Mustern, Beschneidung.
3. **README mit Bildern:** hat bisher keine; der Nutzer möchte in jeder README Screenshots (`docs/images/`, relative
   Links). Nur neutrale Beispiel-PDFs zeigen, keine Vorlesungsunterlagen oder privaten Dateien.

## 5. Offene Probleme und Fragen an den Nutzer

- **Testskripte fehlen:** Sie lagen im temporären Ordner und sind weg. Ihr Inhalt steht noch in den lokalen
  Claude-Verläufen unter `%USERPROFILE%\.claude\projects\C--Projekte-PDF-Editor\`, vor allem in `b637007a-….jsonl` und
  `a8d9d11b-….jsonl` (Write-Aufrufe und spätere Patches). Namen: `ink_test.py`, `scan_mode_test.py`,
  `gpu_layer_test.py`, `scribble_test.py`, `pen_auto_test.py`, `skip_update_test.py`, `media_close_test.py`,
  `search_ui_test.py`, `live_update_test.py`, `bench_render.py`, `shot_view.py`. Ins Repo aufnehmen?
- **Alter Projektordner:** `%USERPROFILE%\Projekte\PDF Editor` ist noch da, sauber und auf demselben Commit wie
  `C:\Projekte\PDF Editor`. Nur im neuen Ordner arbeiten. Löschen nur mit OK des Nutzers.
- **Software-Eintrag** `C:\Projekte\_Software\PDF Editor.json` nennt Python 3.12. Gebaut und getestet wurde mit
  **3.14.0**, so steht es auch in `LIZENZEN.txt`. Außerdem fehlen dort `pyinstaller` (`requirements-dev.txt`) und die
  GitHub CLI (für Releases). Ob 3.12 Absicht ist (zweites Gerät), ist unklar.
- **Komplexe Vektorseiten stocken** beim ersten Anzeigen bis ~170 ms: MuPDF erzeugt die Displayliste einer Seite am
  Stück (`renderer._displaylist`). Bekannt, nicht behoben.
- **Rückgängig verschiebt die Bildlaufposition** leicht (Szene wird neu aufgebaut). Im Test aufgefallen, nicht
  untersucht.
- **Scans als Schwarz-Weiß (JBIG2/CCITT), CMYK oder gedreht** laufen weiter über normale Kacheln, nicht als Textur.
- Schalter für `scan_textures` und `gpu_ink` gibt es nur als QSettings-Werte, nicht im Einstellungsdialog.
- Die .exe ist nicht signiert, Windows warnt beim ersten Start.
- Letzter Eintrag im Fehlerprotokoll: 01.12.2026, Version 0.2.9 – der in 0.2.10 behobene Medien-Fehler.

## 6. Entscheidungen und gescheiterte Ansätze

**Entscheidungen**
- **Direct3D 11 über QRhiWidget:** OpenGL und Vulkan sind auf der Intel Iris Xe im Fenster auf 60 Hz begrenzt; die
  normale Darstellung schafft ~50 Bilder/s.
- **MuPDF rastert nur auf dem Prozessor**, im Haupt-Thread in Zeitscheiben (8 ms, bei Bewegung 2 ms).
- **Updates über öffentliche Releases** mit festen Dateinamen und `version.json`. Der frühere Gist war über GitHubs
  Größengrenze: `git push` wird dort abgelehnt, die API funktioniert. Er bleibt Brücke für Versionen bis 0.2.8.
- **Repo öffentlich** auf ausdrücklichen Wunsch des Nutzers (21.11.2026), Ausnahme von seiner Regel „immer privat“.
  Das Feedback-Repo `pdf-editor-feedback` bleibt privat.
- **Installation pro Benutzer**, damit keine Adminrechte nötig sind und das Selbst-Update schreiben darf.
- **Start im Maus-Werkzeug** (Wunsch), dafür wechselt der Stift beim Ziehen automatisch.
- **Farbige Emoji-Symbole** bleiben, obwohl sie den Start etwas verlängern (Wunsch).

**Gescheitert – nicht wiederholen**
- **Rendern in mehreren Threads:** PyMuPDF hält die Python-Sperre bei jedem Aufruf und hat nur einen gemeinsamen
  Kontext ohne Sperren. Auch direkte C-Aufrufe über `ctypes` waren gleich schnell oder langsamer.
- **Schleifen kompilieren (C/Rust/Cython):** nach Messung nicht lohnend, kein Compiler installiert.
- **Schriftglättung einstellbar:** Missverständnis, zurückgebaut. Gemeint war die Glättung der Stiftstriche.
- **`faulthandler.enable()`:** stürzt in Windows-Dateidialogen ab. Nie verwenden.
- **Scan-Prüfung über MuPDF-Vorschau:** entpackt jedes Mal das ganze JPEG (~110 ms). Stattdessen
  `FZ_DONT_DECODE_IMAGES` (0,3 ms).

## 7. Wichtiges Wissen

### Vorgaben des Nutzers
- Auf Deutsch antworten, Commit-Nachrichten auf Deutsch.
- Fertige, getestete Änderungen selbstständig committen und pushen. Force-Push, Historie umschreiben und Branches löschen
  nur nach Rückfrage.
- **.exe nur auf ausdrücklichen Wunsch bauen, Veröffentlichen nur auf ausdrücklichen Wunsch.** Jeder Build bekommt eine
  eigene Nummer (`build.py` erhöht sie selbst).
- **Nur das Pseudonym „Critical-Error-149“** in Dateien, Commits und Builds; keine Namen, E-Mail-Adressen oder Pfade mit
  Benutzernamen. Vor jedem Commit den Diff darauf und auf Token/Schlüssel prüfen.
- Nur testen, was von der Änderung betroffen ist; was schon belegt ist, nicht wiederholen.
- Vor Downloads, Installationen und dem Aktualisieren von Abhängigkeiten fragen.
- Für Nutzer Sichtbares unter „## Neu“ in `CHANGELOG.md` eintragen (Pflicht für Releases) und README nachziehen.

### Befehle (im Projektordner)
```powershell
py -3 main.py [datei.pdf]            # starten; oder "PDF Editor starten.bat"
py -3 -m pip install -r requirements-dev.txt
py -3 build.py                       # nur bauen (~3-5 min, erhöht die Version)
py -3 build.py --release             # bauen + Release + Gist-Brücke; alles muss gepusht sein
py -3 tools/feedback_lesen.py        # Feedback lesen; oder "Feedback lesen.bat"
qsb --glsl "100 es,120,150" --hlsl 50 --msl 12 -o x.vert.qsb x.vert   # Shader (qsb.exe liegt im PySide6-Ordner)
```
Geprüft mit Python 3.14.0, PySide6 6.11.2, PyMuPDF 1.28.2, Inno Setup 6.7.3. `py -3` benutzen: `python` kann auf dem PC
Anaconda ohne PyMuPDF sein. `gh` liegt unter `C:\Program Files\GitHub CLI\gh.exe`, evtl. nicht im PATH.

Gebraucht werden: angemeldete GitHub CLI (Releases), Feedback-Token in `%LOCALAPPDATA%\PDF Editor\feedback\token.txt`
(Build setzt es ein), privater Feedback-Schlüssel in `%USERPROFILE%\PDF Editor Schlüssel\` (nur zum Lesen). Beides nie
committen.

Testdateien: `C:\Projekte\PDF Editor Tests\` (Vorlesungs-PDFs, 726-MB-Fachbuch, Foto, MP4, alte Builds). Nichts davon
ins Repo.

### Protokolle
`%LOCALAPPDATA%\PDF Editor\`: `fehler.log`, `absturz-*.dmp`, `haenger.log` (Hänger ab 20 s), `qt.log`.

### Fallen beim Testen
- Tests nutzen die **echten Einstellungen** (`HKCU\Software\PDFEditor\PDFEditor`): berührte Schlüssel samt `recent`,
  `last_dir`, `geometry`, `browser_dir` sichern und per `atexit` zurückschreiben. `PDFEDITOR_INSTANCE_NAME` setzen, damit
  nichts beim laufenden Programm landet.
- `processEvents()` führt `deleteLater()` nicht aus; dafür
  `QCoreApplication.sendPostedEvents(None, QEvent.DeferredDelete)`.
- Prüfpunkte müssen im sichtbaren Bereich und auf der Seite liegen, sonst liest man Schwarz.
- Anmerkungen nie über eine temporäre Seite halten (`doc[i].annots()`): Absturz. Seite in einer Variable behalten.
- Drucktests nur auf „Microsoft Print to PDF“, danach den Standarddrucker wiederherstellen.
- Die Claude-App leitet neue Dateien unter `%LOCALAPPDATA%` in ihren eigenen Cache um; der Nutzer sieht sie nicht, und
  eine solche Kopie verdeckt die echte Datei. Dateien für den Nutzer unter `%USERPROFILE%` ablegen.
- Bash-Heredocs verschlucken Backslashes, `Set-Content` in PowerShell 5.1 kann Umlaute zerstören: Skripte als Datei
  schreiben.

### Fallen im Code
- `fitz.csRGB` verfälscht Farben beim direkten Zeichnen auf eine neue Pixmap; `renderer._transparent_pixmap` benutzen.
- `get_image_info(xrefs=True)` und `get_images()` können 90–240 ms kosten.
- Durchsichtige Kacheln ohne Überstand zeichnen (`_core_quad`), sonst sieht man Nähte in Markern.
- Betrifft eine Änderung nur Grafikkarten-Striche, wird keine Kachel neu gerendert (`ink.tiles_unchanged`). Nichts bauen,
  das dann auf `tile_ready` wartet.
- Seiteninhalt geändert → `document.changed` senden; `page_changed` ist nur für Anmerkungen (Inhalt bleibt
  zwischengespeichert).
- `QDialog.hide()` während `exec()` beendet die Schleife und sperrte das Hauptfenster.
- Zeitgeber immer der Ansicht als Elternobjekt geben. Medien-Player nur über `media.retire()` abbauen (Deadlock).
- Im Downloader kein `reply.deleteLater()` (Absturz).
- `installer/PDF Editor.iss` braucht UTF-8 mit BOM, `.bat`-Dateien ASCII mit CRLF.
- Keine Qt-Module einpacken, die nur unter GPL stehen (z. B. Charts, Virtual Keyboard). Neue Fremdteile in
  `LIZENZEN.txt` und `licenses/` eintragen.

## 8. Noch laufend oder nicht zusammengeführt

Nichts: keine Prozesse, Stashes, zusätzlichen Worktrees oder Branches (nur `main`). `build/` und `dist/` sind nicht im
Git; in `dist/` liegen die Builds 0.2.5 bis 0.2.10. Lokal fehlt der Tag `v0.2.10`, er wurde auf GitHub angelegt
(`git fetch --tags` holt ihn).
