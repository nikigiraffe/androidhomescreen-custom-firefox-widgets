# Startseite-Widgets (Android) – Übergabe

Kleine Android-App mit **zwei Homescreen-Widgets**. Beide öffnen die persönliche Startseite des Nutzers (GitHub Pages, eigenes Repository) direkt im jeweiligen Browser:

- «Startseite (Firefox)»: Paket `org.mozilla.firefox`
- «Startseite (Firefox Nightly)»: Paket `org.mozilla.fenix`

Sie ersetzen die Firefox-Suchwidgets in einem Samsung-Widget-Stapel. Das Handy ist ein Samsung mit One UI.

## Zusammenarbeit mit dem Nutzer

- Antworten auf **Deutsch (Schweiz)**: «ss» statt «ß», Anführungszeichen «…».
- Vor jeder Aufgabe kurz empfehlen, welches Claude-Modell und welchen Effort der Nutzer wählen soll (Usage sparen).
- Der Nutzer arbeitet meist **am Handy** und kann dort auf GitHub **keine Ordner hochladen**. Deshalb liegt das ganze Android-Projekt als **`projekt.zip`** im Repository. Der Workflow entpackt es beim Bauen.
- Installiert wird die APK aus dem GitHub-Release **«neueste»** (Datei `Startseite-Widgets.apk`), an Google Play vorbei.

## Aufbau des Repositorys

- `projekt.zip`: das komplette Gradle-Projekt (Inhalt siehe unten)
- `.github/workflows/build.yml`: entpackt `projekt.zip` nach `projekt/`, baut mit Java 17 und Gradle 8.11.1 `assembleRelease` und ersetzt das Release `neueste` mit der neuen APK. Läuft bei jedem Push auf `main` oder manuell.

**Wenn du (Claude Code) das Repository geklont hast**, kannst du das Projekt auch entpackt ins Repository legen und den Workflow vereinfachen. Frag den Nutzer vorher. Solange er am Handy nur Dateien hochlädt, muss die ZIP-Variante funktionieren.

## Inhalt von projekt.zip

- AGP 8.7.3, `compileSdk`/`targetSdk` 35, `minSdk` 26, Java, **keine Abhängigkeiten**
- Paket/ID: `ch.startseite.widget`
- **Fester Signierschlüssel** `app/startseite.keystore` (Passwort und Alias: `startseite`), damit sich Updates über die alte Version installieren lassen. Nicht austauschen, sonst muss der Nutzer die App deinstallieren und verliert seine Einstellungen.
- Bei jeder Änderung `versionCode`/`versionName` in `app/build.gradle` erhöhen. Aktuell: 4 / 1.3.
- `MainActivity.java`: Einrichtungsbildschirm (im Code gebaut, ohne Layout-XML) mit Startseiten-URL und Widget-Text, gespeichert in SharedPreferences `cfg` (`url`, `label`). Beim Speichern werden alle Widgets aktualisiert.
- `BaseWidget.java`: baut die RemoteViews. Das echte Browser-Icon kommt per `getApplicationIcon(pkg)` als Bitmap. Ein Tippen öffnet `ACTION_VIEW` mit der URL und `setPackage(pkg)`. Ohne URL öffnet sich die Einrichtung. `FirefoxWidget`/`NightlyWidget` geben nur das Paket an.
- `AndroidManifest.xml`: `<queries>` für beide Firefox-Pakete, zwei Receiver mit je einem `appwidget-provider`.
- `res/layout/widget.xml`: durchsichtiges FrameLayout, darin eine **44 dp hohe Pille**, senkrecht zentriert: Browser-Icon (26 dp), Text (16 sp, `#E6E6EA`), Häuschen-Icon rechts (22 dp).
- `res/drawable/pill.xml`: `#1C1B22`, Eckenradius 22 dp.

## Vom Nutzer entschieden

- Design-Grundlage: «Schlank», aber in der **Grösse von Design 1** («Klassisch», ca. Höhe der Firefox-Suchleiste). Das Häuschen rechts bleibt.
- Widget-Text: **«Start Page»** (englisch). Der alte gespeicherte Text «Meine Startseite» wird automatisch zu «Start Page».

## Update-Ablauf für den Nutzer

1. Die neue `projekt.zip` ins Repository hochladen (ersetzt die alte).
2. Im Reiter «Actions» auf das grüne Häkchen warten.
3. «Releases» → «Startseite-Widgets» → `Startseite-Widgets.apk` herunterladen und installieren.
4. Sieht ein Widget noch alt aus, es entfernen und neu hinzufügen.
