# Langos-Kasse

Einfache Kassen-App für den Langos-Verkauf. Läuft auf Android und iPhone als Web-App vom Startbildschirm, auch offline.

- 5 Sorten als große Bildkacheln: Nutella, Puderzucker, Tomate & Mozzarella, Schmand & Käse, Rauchfleisch & Käse
- Antippen = +1, rotes **−** = −1, „Alles leeren“ = Bon zurücksetzen
- Gegebenes Geld über Schnellknöpfe (Passend, 5, 10, 20, 50 € – ein Tipp setzt den Betrag) oder Ziffernblock, Rückgeld wird sofort angezeigt
- Übersicht heute/gesamt: Umsatz, verkaufte Langos, Verkäufe, Ø pro Verkauf, Stück und Umsatz pro Sorte, Storno, CSV-Export
- Einstellungen: Preise, Passwort, **Alles zurücksetzen** (nur mit Passwort)
- Optional: **zentrale Speicherung** mit Firebase, damit mehrere Handys dieselben Daten sehen – mit **Benutzerkonten**: nur freigegebene Verkäufer können kassieren, nur Admins verwalten Preise, Konten und das Zurücksetzen

Standardpreise: Nutella 6 €, Puderzucker 6 €, Schmand & Käse 7 €, Rauchfleisch & Käse 9 €, Tomate & Mozzarella 9 € (in der App änderbar).

## 1. Veröffentlichen mit GitHub Pages

1. Im Repository auf **Settings → Pages** gehen.
2. Unter *Build and deployment* bei **Source** „Deploy from a branch“ wählen, Branch **main**, Ordner **/ (root)**, speichern.
3. Nach ca. 1 Minute ist die App erreichbar unter
   `https://m1305.github.io/Langos-Verkaufsapp/` (Groß-/Kleinschreibung beachten, sie muss genau dem Repository-Namen entsprechen)

GitHub Pages ist bei privaten Repositories nur mit einem kostenpflichtigen GitHub-Tarif verfügbar. Bei einem kostenlosen Konto muss das Repository dafür öffentlich sein. Das ist unbedenklich: Im Code stehen keine Geheimnisse, und die Verkaufsdaten liegen in Firebase, nicht auf GitHub.

## 2. Auf dem Handy installieren

- **iPhone:** Adresse in **Safari** öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.
- **Android:** Adresse in **Chrome** öffnen → Menü ⋮ → **App installieren** (bzw. „Zum Startbildschirm hinzufügen“).

## 3. Zentrale Speicherung einrichten (Firebase, kostenlos)

Ohne diesen Schritt speichert jedes Handy nur für sich. Mit Firebase sehen alle Handys dieselben Verkäufe und Preise, live. Verkäufer melden sich mit Benutzername und Passwort an, du als Admin mit deiner E-Mail. Nur Konten, die du freigibst, können kassieren. Fällt das Internet aus, speichert das Handy weiter und überträgt später automatisch.

1. Auf <https://console.firebase.google.com> mit einem Google-Konto anmelden → **Projekt hinzufügen**, Name z. B. `langos-kasse` (Google Analytics kann aus bleiben).
2. **Build → Authentication → Jetzt starten → Sign-in method → E-Mail/Passwort** aktivieren (nur den ersten Schalter, „E-Mail-Link“ bleibt aus).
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
7. Speichern (Commit). Nach ca. 1 Minute die App neu öffnen. Es erscheint die Anmeldung.

### Dich selbst zum Admin machen (einmalig)

1. In der App auf **Neues Konto anlegen**, Name, **deine echte E-Mail** (statt eines Benutzernamens) und Passwort eingeben. Die App zeigt „Warte auf Freigabe“.
2. In der Firebase-Konsole unter **Authentication → Users** die **User UID** deines Kontos kopieren.
3. Unter **Firestore Database → Daten → Sammlung starten**: Sammlungs-ID `roles`, Dokument-ID = die kopierte UID, ein Feld `role` (Typ string) mit dem Wert `admin`. Speichern.
4. Die App geht automatisch weiter zur Kasse. Unter **Einstellungen** steht „Admin“, oben im Kopf leuchtet ein grüner Punkt.

### Verkäufer freigeben

1. Die Verkäuferin oder der Verkäufer legt in der App ein eigenes Konto mit **Benutzername** (3–30 Zeichen: a–z, Ziffern, Punkt, Minus, Unterstrich) und Passwort an und sieht „Warte auf Freigabe“.
2. Du öffnest **Einstellungen → Verkäufer verwalten** und tippst auf **Freigeben**. Auf dem Handy des Verkäufers geht es sofort weiter.
3. Dort kannst du Konten auch wieder **entfernen** oder zum **Admin** machen.

Wer nicht freigegeben ist, kommt nicht über den Anmeldebildschirm hinaus und kann weder Verkäufe sehen noch buchen. Das prüft die Firebase-Datenbank selbst über die Regeln aus `firestore.rules`, nicht nur die App.

**Registrierung in der App steuern:** Unter **Einstellungen → Verkäufer verwalten** schaltest du mit **Neue Registrierungen erlauben** ein oder aus, ob sich neue Konten anmelden können. Ist der Schalter aus, verschwindet „Neues Konto anlegen“, und die Datenbank lehnt neue Freigabe-Anfragen ab. Für einen neuen Verkäufer schaltest du ihn kurz ein, gibst das Konto frei und schaltest wieder aus.

Wenn sich auch keine leeren Login-Konten anlegen lassen sollen (die ohne Freigabe ohnehin nichts dürfen): In der Firebase-Konsole unter **Authentication → Einstellungen → Nutzeraktionen** „Erstellen (Registrierung) aktivieren“ ausschalten. Neue Konten legst du dann selbst unter **Authentication → Users → Nutzer hinzufügen** an und gibst sie danach in der App frei. Für einen Benutzernamen trägst du dort als E-Mail `benutzername@user.<authDomain>` ein, z. B. `max@user.langos-kasse.firebaseapp.com`. Danach kann sich die Person mit `max` anmelden.

Verkäufe, die vorher nur auf einem Handy gespeichert waren, werden beim ersten Verbinden einmalig hochgeladen.

Der kostenlose Firebase-Tarif (Spark) reicht für einen Verkaufsstand bei Weitem aus (50.000 Lesevorgänge und 20.000 Schreibvorgänge pro Tag).

## Rechte, Passwort und Zurücksetzen

**Mit zentraler Speicherung (Benutzerkonten):**

| | Admin | Verkäufer | nicht freigegeben |
| --- | --- | --- | --- |
| Kassieren, Übersicht ansehen | ✓ | ✓ | – |
| Verkauf stornieren | ✓ alle | ✓ nur selbst gebuchte | – |
| Preise ändern | ✓ | – | – |
| Konten freigeben, entfernen, zum Admin machen | ✓ | – | – |
| Alles zurücksetzen | ✓ mit Eingabe des eigenen Admin-Passworts | – | – |
| Eigenes Passwort ändern | ✓ | ✓ | – |

- Jede Person hat ihr eigenes Login-Passwort und kann nur das eigene ändern (**Einstellungen → Mein Passwort ändern**). Das Admin-Passwort kennst und änderst nur du.
- Benutzernamen sind intern Adressen ohne echtes Postfach (`max@user.<authDomain>`). Deshalb gibt es für sie keine E-Mail zum Zurücksetzen.
- **Verkäufer hat das Passwort vergessen:** Das Konto in der Firebase-Konsole unter **Authentication → Users** löschen (⋮ → Konto löschen). Die Person legt mit demselben Benutzernamen ein neues Konto an, und du gibst es in der App wieder frei.
- **Du hast dein Admin-Passwort vergessen:** Auf dem Anmeldebildschirm deine E-Mail eingeben und **Passwort vergessen?** antippen. Firebase schickt dir eine E-Mail zum Zurücksetzen.
- In der Übersicht sind Verkäufe, die nicht vom Admin gebucht wurden, gelb hinterlegt und mit dem Namen des Verkäufers markiert.
- Ein Admin kann sich nicht selbst die Rechte entziehen. So sperrst du dich nicht versehentlich aus.

**Ohne zentrale Speicherung** gibt es keine Konten. Dann schützt ein einfaches Passwort pro Handy das Zurücksetzen (**Einstellungen → Passwort festlegen**).

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | die komplette App |
| `config.js` | Firebase-Zugangsdaten (leer = nur lokal) |
| `firestore.rules` | Sicherheitsregeln zum Einfügen in Firebase (wer was darf) |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | Installation und Offline-Betrieb |
| `lib/` | Firebase-Bibliotheken (v10.14.1), damit die App offline startet |
