# Werkstatt-Manager

Web-App für die Werkstatt: Kunden und Fahrzeuge verwalten, Fahrzeugschein scannen,
Material recherchieren, Angebote mit Stundensatz erstellen, Serviceheft mit Druckprotokoll,
Inspektionen nach Herstellervorgabe und Nachrichten per WhatsApp.

Die App besteht aus **einer einzigen Datei** (`index.html`), braucht keinen Server und
keine Anmeldung. Alle Daten bleiben im Browser des jeweiligen Geräts.

## Online stellen mit GitHub Pages

1. Auf github.com ein neues Repository anlegen, z. B. `werkstatt-manager`.
2. **Add file → Upload files**: die Dateien `index.html`, `README.md`, `.nojekyll`
   und `.gitignore` aus diesem Ordner hochladen (die ZIP-Datei vorher entpacken)
   und mit **Commit changes** bestätigen.
3. **Settings → Pages**: bei *Build and deployment* die Quelle **Deploy from a branch**
   wählen, Branch **main**, Ordner **/ (root)**, dann **Save**.
4. Nach ein bis zwei Minuten ist die App erreichbar unter
   `https://DEIN-NAME.github.io/werkstatt-manager/`.

Hinweis: GitHub Pages ist für öffentliche Repositories kostenlos. Für private Repositories
ist ein bezahlter GitHub-Tarif nötig. Im Repository liegt nur der Programmcode, **keine
Kundendaten** – die entstehen erst im Browser auf deinem Gerät.

## Als App auf dem iPhone (Vollbild, offline startbar)

Die App ist eine installierbare Web-App (PWA): kein Browser-Rahmen, eigenes Symbol, Start auch ohne Internet.

1. Alle Dateien aus diesem Ordner ins GitHub-Repository hochladen: `index.html`, `manifest.webmanifest`,
   `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` und `apple-touch-icon.png` (dein Logo als App-Symbol).
2. Adresse in **Safari** öffnen, einmal komplett laden lassen.
3. **Teilen → Zum Home-Bildschirm → Hinzufügen**. Die App startet danach im Vollbild.

**Wichtig:** Auf dem iPhone hat die Home-Bildschirm-App einen **eigenen Datenspeicher**, getrennt von Safari.
Daten, die du vorher in Safari eingegeben hast, sind dort nicht sichtbar. Sichere sie in Safari unter
**⚙︎ → Datensicherung** und spiele die Datei in der Home-Bildschirm-App wieder ein. Danach nur noch dort arbeiten.
Sichere regelmäßig. Löscht du die App vom Home-Bildschirm, sind die Daten weg.

## Auf dem iPhone installieren

1. Die Adresse in **Safari** öffnen.
2. **Teilen** (Quadrat mit Pfeil) → **Zum Home-Bildschirm** → **Hinzufügen**.
3. Optional unter **⚙︎ → Logo** dein Logo hochladen (wird als Symbol übernommen; danach das
   Symbol auf dem Home-Bildschirm löschen und neu hinzufügen).

## KI-Funktionen (optional)

Unter **⚙︎ → KI-Funktionen** den eigenen Anthropic-API-Schlüssel eintragen
(console.anthropic.com, Abrechnung nach Verbrauch). Damit laufen Fahrzeugschein-Scan,
Material-Recherche, Inspektionsplan und Herstellervorgaben-Suche.

- Der Schlüssel wird nur im Browser gespeichert und direkt an Anthropic gesendet.
- Auf jedem Gerät muss er einmal eingetragen werden.
- Den Schlüssel **nie** in den Code oder ins Repository schreiben.
- Ohne Schlüssel (kostenlos) nutzt du den **Chat-Modus**: In den Bereichen Fahrzeuge, Material
  und Inspektion tippst du auf „Anfrage kopieren“, fügst sie im Claude-Chat ein (beim
  Fahrzeugschein mit angehängtem Foto) und fügst die Antwort wieder in der App ein.

## Daten sichern

Die Daten liegen nur im Browser (localStorage). Unter **⚙︎ → Datensicherung** eine Sicherung
herunterladen und auf dem anderen Gerät wieder einspielen. Regelmäßig sichern, sonst sind
die Daten beim Löschen des Browserspeichers verloren. Sicherungsdateien enthalten
Kundendaten und gehören **nicht** ins Repository (die `.gitignore` verhindert das bei
Git-Nutzung).

## Updates einspielen

Neue `index.html` im Repository hochladen (**Add file → Upload files**, gleiche Datei
überschreiben). Die Daten im Browser bleiben erhalten, solange die Adresse gleich bleibt.
Wird die Adresse geändert (anderer Benutzername oder Repository-Name), liegen die Daten
unter der neuen Adresse nicht vor – vorher sichern und dort einspielen.

## Hinweise

- KI-Angaben (Preise, Intervalle, Herstellervorgaben) sind Schätzungen. Verbindlich sind
  Herstellerunterlagen und Lieferantenkataloge.
- Aufgerufen wird die Anthropic-Schnittstelle direkt aus dem Browser. Nutze die App mit
  eingetragenem Schlüssel nur auf eigenen Geräten.
