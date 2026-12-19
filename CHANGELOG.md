# Änderungsverlauf

Die Versionsnummer steht in der App hinter dem Namen und unten auf jeder Seite.
Bei jeder Änderung erhöht sich die letzte Zahl um 1 (1.0.0 → 1.0.1 → 1.0.2 …).

## 1.0.15
- App-Symbol füllt die ganze Fläche: apple-touch-icon.png jetzt 512 × 512 px, randlos.
- Automatisches Ersatzsymbol füllt das Quadrat ebenfalls komplett, wenn das Logo einen eigenen Hintergrund hat.

## 1.0.14
- Inspektion: Materialbedarf je Inspektion nach Herstellervorgabe recherchieren (oder per Chat). Das Material steht
  direkt unter jeder Inspektion (mit Summe), wird beim Fahrzeug gespeichert und kann mit „Material ins Angebot“
  gesammelt ins Angebot und mit „Ins Serviceheft“ als verwendetes Material übernommen werden.

## 1.0.13
- Eigenes Logo (MK) als App-Symbol: apple-touch-icon.png, icon-192/512 und maskierbares Symbol mitgeliefert.
- Das Logo ist als Standard in der App hinterlegt und erscheint auf jedem Gerät sofort (Einstellungen → Logo
  ersetzt oder entfernt es).

## 1.0.12
- Echte App-Installation auf dem iPhone/Android: Manifest (Vollbild ohne Safari-Leiste), Symbole und Service Worker
  (Start auch ohne Internet).
- iPhone: Speichern von PDF/Sicherung öffnet den Teilen-Dialog (Drucken, In Dateien sichern).

## 1.0.11
- Neue Karte „Teile suchen“ (Material und Fahrzeug-Detailansicht): Link zu oemly.com und bandel-online.de,
  FIN, HSN und TSN des Fahrzeugs per Tipp kopieren.

## 1.0.10
- Serviceheft: Jeder Eintrag hat „📄 PDF“ (A4, mit Logo, Fahrzeug- und Halterdaten, Unterschriftszeilen).
  Zusätzlich „Gesamtes Heft als PDF“.

## 1.0.9
- Material: Bei jedem recherchierten Teil gibt es „🔎 Bandel“. Der Button kopiert den Suchbegriff (Teil + Marke/Modell)
  und sucht ihn auf bandel-online.de. Zusätzlich: Link zum Shop und Anzeige von HSN/TSN des Fahrzeugs.
- Einstellungen: Adresse für die Teile-Suche anpassbar ({q} = Suchbegriff).

## 1.0.8
- Fahrzeug-Detailansicht: FIN steht in voller Breite, HSN und TSN darunter nebeneinander;
  lange Werte überlappen keine Nachbarfelder mehr.
- Scan: TSN wird auf 3, HSN auf 4 Zeichen begrenzt (zu lange Werte werden gekürzt und orange markiert).

## 1.0.7
- Scan-Prüfansicht: Halter, Anschrift, Motor und FIN stehen in voller Breite, die FIN zeigt einen
  Zeichenzähler (z. B. 17/17) und ist in Festschrift dargestellt.
- „Rohantwort der KI anzeigen“ zeigt, was die KI genau gelesen hat (für die Fehlersuche).
- Genauere Anweisung für HSN/TSN („Schlüsselnummer zu 2 und 3“).

## 1.0.6
- Fahrzeugschein-Scan deutlich genauer: Das Foto wird zusätzlich in zwei vergrößerte Hälften zerlegt,
  die KI bekommt eine genaue Beschreibung aller Feldcodes (A, B, C.1.x, D.x, E, P.x, 2, 3) und
  liest Zeichen für Zeichen.
- Automatische Prüfung: FIN (17 Zeichen, I/O/Q werden zu 1/0/0 korrigiert), Kennzeichen-Format,
  Erstzulassung → Jahr, HSN/TSN, Motor aus Hubraum/kW/Kraftstoff, Namen in Großbuchstaben → normale Schreibweise.
- Unsichere oder auffällige Felder werden orange markiert.
- Neu angelegte Fahrzeuge übernehmen die Kategorie des Kunden.

## 1.0.5
- Kompaktere, übersichtlichere Darstellung: kleinere Abstände, Kopfzeile mit Menü bleibt oben stehen.
- Menü mit Symbolen und logischer Reihenfolge; aktiver Tab wird automatisch ins Bild gescrollt.
- Formulare (Neuer Kunde, Neues Fahrzeug, Fahrzeugschein, neuer Serviceeintrag) sind eingeklappt.
- Suchfeld in der Kunden- und Fahrzeugliste; Listen zeigen nur noch ✕ – Bearbeiten und WhatsApp
  stehen in der Detailansicht.
- Eingabefelder mit 16 px Schrift, damit Safari auf dem iPhone beim Tippen nicht zoomt.

## 1.0.4
- Neben „In Claude öffnen“ gibt es überall „In ChatGPT öffnen“ (Scan, Material, Inspektion, Fahrzeug).

## 1.0.3
- Einstellungen → Logo: „App-Symbol als Datei laden (PNG)“ erzeugt aus dem Logo die Datei
  apple-touch-icon.png (180 × 180 px). Liegt sie neben der index.html auf GitHub, nutzt die App
  sie als festes Home-Bildschirm-Symbol; sonst wird das Symbol weiter automatisch aus dem Logo erzeugt.

## 1.0.2
- Versionsnummer im Kopf deutlich sichtbar direkt hinter dem Namen (farbig, mit Rahmen).

## 1.0.1
- Fahrzeug: neue Karte „Anfrage an Claude“ (Inspektionsplan, Material, Herstellervorgabe, freie Frage)
  mit Button „In Claude öffnen“ und Feld zum Einfügen der Antwort.
- Chat-Modus: „In Claude öffnen“ zusätzlich bei Scan, Material und Inspektion.

## 1.0.0
- Erste nummerierte Version.
- Kunden und Fahrzeuge mit Kategorie (Kunde, Familie, Freunde), Detailansicht beim Antippen.
- Fahrzeugschein-Scan, Material-Recherche, Inspektion und Herstellervorgaben (per API-Schlüssel
  oder über den Claude-Chat).
- Angebote mit Stundensatz, Serviceheft mit Druckprotokoll, WhatsApp-Nachrichten.
- Logo, Versionen (Stand-Sicherung) und Datensicherung.
