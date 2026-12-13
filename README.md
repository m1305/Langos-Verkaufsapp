# Langos-Kasse

Einfache Kassen-App für den Langos-Verkauf. Läuft auf Android und iPhone als Web-App vom Startbildschirm, auch offline.

- 5 Sorten als große Bildkacheln: Nutella, Puderzucker, Tomate & Mozzarella, Schmand & Käse, Rauchfleisch & Käse
- Antippen = +1, rotes **−** = −1, **×** am Bon = Sorte entfernen
- Gegebenes Geld über Schnellknöpfe (Passend, 5, 10, 20, 50 € – ein Tipp setzt den Betrag) oder Ziffernblock, Rückgeld wird sofort angezeigt
- Übersicht heute/gesamt: Umsatz, verkaufte Langos, Verkäufe, Ø pro Verkauf, Stück und Umsatz pro Sorte, Storno, CSV-Export
- Einstellungen: Preise, Gerätename, Passwort, **Alles zurücksetzen** (nur mit Passwort)
- Optional: **zentrale Speicherung** mit Firebase, damit mehrere Handys dieselben Daten sehen

Standardpreise: Nutella 6 €, Puderzucker 6 €, Schmand & Käse 7 €, Rauchfleisch & Käse 9 €, Tomate & Mozzarella 9 € (in der App änderbar).

## 1. Veröffentlichen mit GitHub Pages

1. Im Repository auf **Settings → Pages** gehen.
2. Unter *Build and deployment* bei **Source** „Deploy from a branch“ wählen, Branch **main**, Ordner **/ (root)**, speichern.
3. Nach ca. 1 Minute ist die App erreichbar unter
   `https://m1305.github.io/langos-verkaufsapp/`

GitHub Pages ist bei privaten Repositories nur mit einem kostenpflichtigen GitHub-Tarif verfügbar. Bei einem kostenlosen Konto muss das Repository dafür öffentlich sein. Das ist unbedenklich: Im Code stehen keine Geheimnisse, und die Verkaufsdaten liegen in Firebase, nicht auf GitHub.

## 2. Auf dem Handy installieren

- **iPhone:** Adresse in **Safari** öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.
- **Android:** Adresse in **Chrome** öffnen → Menü ⋮ → **App installieren** (bzw. „Zum Startbildschirm hinzufügen“).

## 3. Zentrale Speicherung einrichten (Firebase, kostenlos)

Ohne diesen Schritt speichert jedes Handy nur für sich. Mit Firebase sehen alle Handys dieselben Verkäufe, Preise und dasselbe Passwort, live. Fällt das Internet aus, speichert das Handy weiter und überträgt später automatisch.

1. Auf <https://console.firebase.google.com> mit einem Google-Konto anmelden → **Projekt hinzufügen**, Name z. B. `langos-kasse` (Google Analytics kann aus bleiben).
2. **Build → Authentication → Jetzt starten → Sign-in method → Anonym** aktivieren.
3. **Build → Firestore Database → Datenbank erstellen** → Standort `eur3 (europe-west)` → im **Produktionsmodus** starten.
4. In Firestore auf den Reiter **Regeln** gehen, den Inhalt der Datei [`firestore.rules`](firestore.rules) hineinkopieren und **Veröffentlichen**.
5. **Projekteinstellungen (Zahnrad) → Allgemein → Meine Apps → Web-App hinzufügen (`</>`)**, Name `Langos-Kasse`, Hosting nicht nötig. Es wird ein `firebaseConfig`-Block angezeigt.
6. In diesem Repository die Datei [`config.js`](config.js) bearbeiten (Stift-Symbol auf GitHub) und die Werte eintragen:

   ```js
   window.LANGOS_FIREBASE = {
     apiKey: "AIza...",
     authDomain: "langos-kasse.firebaseapp.com",
     projectId: "langos-kasse",
     appId: "1:1234567890:web:abcdef"
   };
   ```
7. Speichern (Commit). Nach ca. 1 Minute die App auf den Handys einmal neu öffnen. Unter **Einstellungen → Speicherung** steht dann „Zentral gespeichert“, oben im Kopf leuchtet ein grüner Punkt.

Verkäufe, die vorher nur auf einem Handy gespeichert waren, werden beim ersten Verbinden einmalig hochgeladen.

Der kostenlose Firebase-Tarif (Spark) reicht für einen Verkaufsstand bei Weitem aus (50.000 Lesevorgänge und 20.000 Schreibvorgänge pro Tag).

## Passwort und Zurücksetzen

- Unter **Einstellungen → Passwort festlegen** einmal ein Passwort vergeben (mind. 4 Zeichen). Mit zentraler Speicherung gilt es für alle Handys.
- **Alles zurücksetzen …** löscht nach Eingabe des Passworts alle Verkäufe (mit zentraler Speicherung auf allen Handys). Optional werden auch die Preise auf die Standardpreise gesetzt.
- Passwort vergessen? In der Firebase-Konsole unter Firestore das Dokument `settings/main` öffnen und das Feld `pw` löschen. Danach kann ein neues Passwort festgelegt werden.

**Hinweis zur Sicherheit:** Das Passwort schützt die Zurücksetzen-Funktion in der App vor versehentlichem oder unbefugtem Löschen am Stand. Die Daten selbst sind durch die Firebase-Regeln nur für Nutzer der App erreichbar. Wer die Adresse der App kennt, kann aber kassieren und die Übersicht sehen. Für einen Verkaufsstand ist das üblich. Für mehr Schutz wäre eine Anmeldung mit Benutzerkonten nötig.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | die komplette App |
| `config.js` | Firebase-Zugangsdaten (leer = nur lokal) |
| `firestore.rules` | Sicherheitsregeln zum Einfügen in Firebase |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | Installation und Offline-Betrieb |
| `lib/` | Firebase-Bibliotheken (v10.14.1), damit die App offline startet |
