# Kochbuch – eigene Web-App

Dateien in diesem Ordner:

| Datei | Wofür |
|---|---|
| index.html | die App |
| config.js | Firebase-Zugangsdaten (anfangs leer) |
| manifest.webmanifest, icon-*.png, icon.svg | App-Symbol und Name für den Homescreen |
| firestore.rules | Sicherheitsregeln für Firebase (Teil 3) |

## Teil 1 – Online stellen mit GitHub Pages (kostenlos)

Am besten am Computer.

1. Auf github.com ein kostenloses Konto anlegen.
2. Oben rechts **+** → **New repository** → Name `kochbuch` → **Public** → **Create repository**.
3. Auf der neuen Seite **uploading an existing file** anklicken, alle Dateien aus diesem Ordner hineinziehen (nicht den Ordner selbst) → **Commit changes**.
4. **Settings** → links **Pages** → bei *Branch* `main` und `/ (root)` wählen → **Save**.
5. Nach 1–2 Minuten steht oben die Adresse, z. B. `https://DEINNAME.github.io/kochbuch/`.

## Teil 2 – Aufs iPhone

1. Die Adresse in **Safari** öffnen.
2. **Teilen** → **Zum Home-Bildschirm** → **Hinzufügen**.
3. App öffnen → Zahnrad oben → Gemini-Schlüssel eintragen → **Speichern** → **Verbindung testen**.
4. Kurzbefehl einrichten: steht in der App unter Einstellungen → „Kurzbefehl fürs Teilen-Menü“.

Ohne Teil 3 speichert die App alles nur auf dem jeweiligen Gerät.

## Teil 3 – Konten und Synchronisierung mit Firebase (kostenlos, optional)

1. console.firebase.google.com → **Projekt hinzufügen** → Name `kochbuch` → Google Analytics aus → erstellen.
2. **Build → Authentication** → **Get started** → **E-Mail/Passwort** aktivieren.
3. **Authentication → Settings → Authorized domains** → `DEINNAME.github.io` hinzufügen.
4. **Build → Firestore Database** → **Create database** → Standort `europe-west3 (Frankfurt)` → **Production mode**.
5. Im Firestore-Tab **Rules** den Inhalt von `firestore.rules` einfügen → **Publish**.
6. Zahnrad → **Project settings** → unten **Web-App hinzufügen** (Symbol `</>`) → Name `kochbuch` → registrieren. Den angezeigten `firebaseConfig`-Block kopieren.
7. Auf GitHub `config.js` öffnen → Stift-Symbol → die Werte eintragen, sodass dort steht:
   `window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", appId: "..." };`
   → **Commit changes**.
8. App neu öffnen → Konto erstellen. Gemini-Schlüssel einmal neu eintragen.

Wichtig: Kein Zahlungsmittel hinterlegen und nicht auf den Blaze-Tarif wechseln – der kostenlose Spark-Tarif reicht.

## Rezepte aus der Claude-Version übernehmen

1. Claude-Version → Import → **Alle Rezepte kopieren**.
2. Neue App → Einstellungen → Daten → **Sicherung einfügen** → **Übernehmen**.

Fotos werden nicht übernommen.
