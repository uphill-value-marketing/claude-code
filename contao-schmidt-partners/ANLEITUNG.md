# Dr. Schmidt Partners – Umsetzung in Contao 5.7

Grundlage: Entwurf `index-fi-v5.html`. Geprüft gegen die Core-Templates von Contao **5.7.9**.

**Prinzip:** Für die Inhalte gibt es nur Core-Inhaltselemente: Text, Überschrift, Bild, Galerie, Liste, Hyperlink, Element-Gruppe, Modul und Formular. Es gibt kein eigenes Bundle, keine Custom Elements und keine Erweiterung.
Eigene Dateien sind nur **ein** Twig-Template (Seitenlayout) und **eine** CSS-Datei. Gestaltet wird über CSS-Klassen, die du im Backend setzt.
Das Erdmann-Grid-Bundle wird nicht gebraucht.

---

## 0. Dateien hochladen

| Aus dem Paket | Ziel auf dem Server |
|---|---|
| `templates/page/layout/kanzlei.html.twig` | `templates/page/layout/kanzlei.html.twig` (Projekt-Root, nicht `files/`) |
| `files/_tmpl/css/kanzlei.css` | `files/_tmpl/css/kanzlei.css` |
| `files/_tmpl/fonts/*` | `files/_tmpl/fonts/` |

Danach:

1. Öffne **Dateiverwaltung → Synchronisieren**.
2. Mach den Ordner `files/_tmpl` **öffentlich** (Ordner bearbeiten → „Öffentlich“). Sonst liefert Contao CSS und Schriften nicht aus.
3. Leere unter **Systemwartung** den Cache, oder führe im Contao-Manager `cache:clear` aus.
4. Lade Logo und Bilder nach `files/` hoch, zum Beispiel nach `files/bilder/`.
   - Wenn möglich, nimm das Logo als **SVG**. Sonst eine PNG in doppelter Größe.
   - Achte auf Dateinamen ohne Leerzeichen und Punkte. Aus `2026-09-16 Dr. Schmidt Partner 174-3-v1.jpg` wird zum Beispiel `partner-hero.jpg`.

> Die Schriftart Fraunces liegt lokal als WOFF2 vor (DSGVO-konform, OFL-Lizenz liegt bei). Die Varianten SOFT 100 und WONK 0 aus dem Entwurf sind fest eingebaut. Als Fließtextschrift ist Tahoma gesetzt, eine Systemschrift. Dafür muss nichts geladen werden.

---

## 1. Theme und Bildgrößen

**Layout → Themes → Neu:** Name „Dr. Schmidt Partners“.

Lege im Theme unter **Bildgrößen** diese Größen an. Bildformate jeweils: `jpg:avif,webp,jpg; jpeg:avif,webp,jpeg; png:webp,png`.

| Name | Breite × Höhe | Modus | Pixeldichten/Skalierung | Größen (`sizes`) | Lazy Loading |
|---|---|---|---|---|---|
| Bühne (volle Breite) | 1920 × – | proportional | `640w, 1024w, 1440w, 1920w, 2560w` | `100vw` | **aus** beim Einstiegsbild, sonst an |
| Mosaik | 120 × 120 | Ausschnitt (Mitte) | `1x, 2x` | – | an |
| Team | 840 × 630 | Ausschnitt | `1x, 2x` | – | an |
| Porträt rund | 220 × 220 | Ausschnitt | `1x, 2x` | – | an |

> Für das Einstiegsbild am besten eine eigene Größe „Bühne Einstieg“ mit denselben Werten anlegen, aber **ohne** Lazy Loading.

---

## 2. Seitenstruktur

```
Dr. Schmidt Partners            (Startpunkt einer Website, Domain sp.webseiten-services.de, Sprache de, Layout „Kanzlei“)
├── Startseite                  (Reguläre Seite, Alias: index)
├── Themen                      (Externe Weiterleitung → /#themen)
│   ├── Unternehmensnachfolge   (Reguläre Seite)
│   ├── Umstrukturierungen
│   ├── Gründungen
│   ├── Nachlassgestaltung
│   └── Betriebsprüfungen
├── Leistungen                  (Externe Weiterleitung → /#themen)
│   ├── Steuerberatung
│   ├── Rechnungswesen
│   ├── Wirtschaftsprüfung
│   ├── Unternehmensberatung
│   └── Gutachterliche Tätigkeiten
├── Impressum                   (Reguläre Seite, „Im Menü verstecken“)
└── Datenschutz                 (Reguläre Seite, „Im Menü verstecken“, Alias: datenschutz)
```

Gibt es später eine eigene Übersichtsseite für die Leistungen, machst du aus „Leistungen“ einfach eine reguläre Seite.

---

## 3. Module (Theme → Frontend-Module)

| Name | Typ | Einstellungen | CSS-Klasse |
|---|---|---|---|
| Menü – Seiten | Navigationsmenü | Startlevel 0, Stoplevel 2, Überschrift „Seiten“ (h3) | – |
| Menü – Rechtliches | Benutzerdefinierte Navigation | Seiten: Impressum, Datenschutz. Überschrift „Rechtliches“ (h3) | `klein` |
| Liste – Themen | Navigationsmenü | Referenzseite: **Themen**, Startlevel 0, Stoplevel 1. Überschrift „Ihre Themen“ (h3) | `linkliste` |
| Liste – Leistungen | Navigationsmenü | Referenzseite: **Leistungen**, Startlevel 0, Stoplevel 1. Überschrift „Unsere Leistungen“ (h3) | `linkliste` |
| Footer – Rechtliches | Benutzerdefinierte Navigation | Seiten: Impressum, Datenschutz, ohne Überschrift | `ftr__nav` |

Legst du unter „Themen“ oder „Leistungen“ eine neue Unterseite an, erscheint sie automatisch in der Liste und im Menü.

---

## 4. Theme-Inhaltselemente (für Header, Menü und Footer)

**Layout → Themes → Dr. Schmidt Partners → Inhaltselemente.** Diese Elemente kann die Redaktion wie normale Inhalte pflegen. Das Seitenlayout setzt sie in die Slots.

| Titel | Typ | Inhalt | CSS-Klasse |
|---|---|---|---|
| Logo Header | Bild | Logo, „Metadaten überschreiben“ → Link: `{{link_url::index}}`, Alt-Text „Dr. Schmidt Partners – zur Startseite“ | – |
| Termin-Link Header | Hyperlink | URL `/#kontakt`, Linktext „Termin vereinbaren“ | `link` |
| Menü – Sprungmarken | Text | Überschrift (h3) „Auf dieser Seite“ und eine Aufzählung mit Links: Start `/#start`, Menschen `/#menschen`, Standort `/#standort`, Themen & Leistungen `/#themen`, Über uns `/#ueber-uns`, Karriere `/#karriere`, Kontakt `/#kontakt` | – |
| Menü – Seiten | Modul | Modul „Menü – Seiten“ | – |
| Menü – Rechtliches | Modul | Modul „Menü – Rechtliches“ | – |
| Footer Logo | Bild | Logo (wie oben, mit Link) | `ftr__logo` |
| Footer Adresse | Text | `Dr. Schmidt Partners` / `[Straße Nr.] · [PLZ] München` / `[Telefon] · [E-Mail]` (Zeilenumbrüche mit Umschalt+Enter) | `ftr__adresse` |
| Footer Rechtliches | Modul | Modul „Footer – Rechtliches“ | – |
| Footer Copyright | Text | `© {{date::Y}} Dr. Schmidt Partners` | `ftr__copy` |

---

## 5. Seitenlayout

**Theme → Seitenlayouts → Neu:**

1. Titel: „Kanzlei“.
2. Art des Layouts: **Twig-Layout mit Slots**.
3. Template: **page/layout/kanzlei**. Speichern, die Slots erscheinen erst danach.
4. Unter „Eingebundene Module“ die Slots so belegen:

| Slot | Inhalt (in dieser Reihenfolge) |
|---|---|
| `logo` | Inhaltselement „Logo Header“ |
| `header` | Inhaltselement „Termin-Link Header“ |
| `menu` | „Menü – Seiten“, „Menü – Sprungmarken“, „Menü – Rechtliches“ |
| `main` | Artikel |
| `footer` | „Footer Logo“, „Footer Adresse“, „Footer Rechtliches“, „Footer Copyright“ |

Weise das Layout dem Startpunkt zu. Alle Seiten erben es.

**Was das Template mitbringt:**
- die Einbindung von CSS und Schrift
- den Skip-Link
- den Burger-Button
- das Overlay-Menü: natives `popover`, ohne Bibliothek. Es schließt per Esc, per ✕ und beim Klick auf einen Link.
- die Struktur `<header>`, `<main id="main">` und `<footer>`

Alle Inhalte kommen aus dem Backend.

---

## 6. Formular „Terminanfrage“ (Formulargenerator)

**Formular-Einstellungen:**
- Titel: „Terminanfrage“
- „Per E-Mail versenden“: an `[kanzlei@example.de]` (**Platzhalter**), Betreff „Terminanfrage über die Website“, Format „Rohdaten“
- „Per Ajax absenden“: an
- Bestätigung: Nachricht „Vielen Dank! Wir melden uns innerhalb eines Werktags bei Ihnen.“
- Nichts in der Datenbank speichern, es sei denn, das ist ausdrücklich gewünscht.

**Felder:**

| Typ | Name | Label | Pflicht | Weitere Einstellungen | CSS-Klasse |
|---|---|---|---|---|---|
| Textfeld | name | Name | ja | – | `halb` |
| Textfeld | email | E-Mail | ja | Eingabeprüfung: E-Mail-Adresse | `halb` |
| Textfeld | telefon | Telefon | – | Eingabeprüfung: Telefonnummer | `halb` |
| Textfeld | wunschtermin | Wunschtermin | – | Platzhalter „z. B. 15.01., vormittags“ | `halb` |
| Select-Menü | thema | Worum geht es? | – | Optionen: „Bitte wählen“ (leerer Wert, Standard), die 5 Themen, die 5 Leistungen, „Sonstiges“ | – |
| Textarea | anliegen | Ihr Anliegen | ja | 6 Zeilen | – |
| Checkbox-Menü | datenschutz | Datenschutz | ja | eine Option, Wert `ja`, Label: `Ich habe die <a href="{{link_url::datenschutz}}">Datenschutzerklärung</a> gelesen und bin mit der Verarbeitung meiner Angaben einverstanden.` | – |
| ALTCHA | – | Spamschutz | – | Spamschutz ohne Cookies und ohne externe Dienste | – |
| Absendefeld | – | Termin anfragen | – | – | – |

Felder mit der Klasse `halb` stehen auf großen Bildschirmen zu zweit nebeneinander.

---

## 7. Startseite – Artikel und Elemente

Jeder Abschnitt ist **ein Artikel**. Die **CSS-ID** des Artikels ist gleichzeitig die Sprungmarke. Die Klassen trägst du unter „Experten-Einstellungen → CSS-ID/Klasse“ ein. Die Einrückung zeigt Elemente innerhalb einer **Element-Gruppe**.

> In den Text-Elementen gilt: **kursiv** = feine, kursive Akzentschrift. **Fett** in Überschriften = blau. **Fett** im Fließtext (`lead`, `more`) = grün unterstrichen.

### Artikel 1 – Einstieg · ID `start` · Klasse `hero`
- Bild · Bühne Einstieg · Klasse `hero__bild full`
- Element-Gruppe · Klasse `hero__text`
  - Überschrift (h1) „Mehr als Ihr Steuerberater“
  - Text „Für unsere Mandanten sind wir …“ · Klasse `pre`
  - Text „Partner“ · Klasse `partner`
  - Liste (ungeordnet): Lösungsfinder, Unternehmensberater, Wirtschaftsprüfer, Sparringspartner · Klasse `roles`
  - Element-Gruppe · Klasse `actions`
    - Text „Zu unseren Mandanten zählen …“
    - Hyperlink `/#kontakt` „Termin vereinbaren“ · Klasse `btn`

### Artikel 2 – Mensch · ID `menschen` · Klasse `sec human linie`
- Element-Gruppe · Klasse `human__top`
  - Text: Überschrift 2 → `Bei uns stehen *Menschen* im Mittelpunkt, *nicht nur Zahlen*` (beide Teile kursiv; der letzte kursive Teil erscheint automatisch grau in einer eigenen Zeile)
  - Galerie · 20 Bilder · Bildgröße „Mosaik“ · Bilder pro Reihe 5 · Klasse `mosaik`
- Element-Gruppe · Klasse `human__body`
  - Text (Absatz „Jeder Mensch bringt …“, „Wertschätzung“ fett) · Klasse `lead`
  - Text (die vier Absätze „Deshalb: …“, „hören wir Ihnen zunächst zu.“ fett) · Klasse `more`

### Artikel 3 – Standort · ID `standort` · Klasse `stage city`
- Bild (München) · Bühne · Klasse `bg`
- Text „Unser Standort“ · Klasse `label hell`
- Text: Überschrift 2 `In München *zuhause*` + Absatz `Für die *Menschen* in der Region.`

### Artikel 4 – Themen & Leistungen · ID `themen` · Klasse `sec themen linie`
- Text „Partner für Ihre Themen“ · Klasse `label`
- Text: Überschrift 2 `Ihre Herausforderungen sind *unser Antrieb*`
- Element-Gruppe · Klasse `spalten`
  - Element-Gruppe
    - Modul „Liste – Themen“
    - Hyperlink `/#kontakt` „Beraten lassen“ · Klasse `btn`
  - Element-Gruppe
    - Modul „Liste – Leistungen“
    - Hyperlink zur Seite „Leistungen“ „Leistungen ansehen“ · Klasse `link`

### Artikel 5 – Über uns (Bühne) · ID `ueber-uns` · Klasse `stage legacy`
- Bild (Flur/Fassade) · Bühne · Klasse `bg`
- Text „Über uns“ · Klasse `label`
- Text: Überschrift 2 `Innovativer **Partner** über *Generationen*`

### Artikel 6 – Über uns (Text) · Klasse `sec about linie`
- Element-Gruppe · Klasse `about__grid`
  - Bild (Team) · Bildgröße „Team“ · Klasse `team`
  - Element-Gruppe
    - Text „Viele Unternehmen unserer Mandanten …“
    - Text `**>70** Jahre Erfahrung` + Zeilenumbruch + `als Kanzlei` · Klasse `jahre` (die fette Zahl wird zum Kreis-Badge)
    - Hyperlink „Mehr erfahren“ · Klasse `link`

### Artikel 7 – Karriere · ID `karriere` · Klasse `sec karriere linie`
- Element-Gruppe · Klasse `karriere__grid`
  - Bild (Porträt) · Bildgröße „Porträt rund“ · Klasse `rund`
  - Text: Überschrift 2 „Karriere“, Absatz „Wir suchen aktuell:“, Überschrift 3 „Teamassistenz / Sekretärin (m/w/d) …“, Absatz „Organisation mit Persönlichkeit. …“
  - Hyperlink „Mehr erfahren“ · Klasse `link`

### Artikel 8 – Kontakt (neu) · ID `kontakt` · Klasse `sec kontakt linie`
- Text „Kontakt“ · Klasse `label`
- Text: Überschrift 2 `Lassen Sie uns *sprechen*` + Absatz „Schreiben Sie uns kurz, worum es geht und wann es Ihnen passt. Wir melden uns innerhalb eines Werktags mit einem Terminvorschlag.“
- Element-Gruppe · Klasse `kontakt__grid`
  - Formular „Terminanfrage“
  - Text · Klasse `kontakt__daten`, mit diesem Inhalt (**Platzhalter**):
    - Überschrift 3 „Adresse“ → Dr. Schmidt Partners / [Straße Nr.] / [PLZ] München
    - Überschrift 3 „Telefon & E-Mail“ → [Telefon als `tel:`-Link] / [E-Mail-Link]
    - Überschrift 3 „Bürozeiten“ → [Mo–Do …] / [Fr …]

---

## 8. Unterseiten (Platzhalter)

Jede Themen- und Leistungsseite, außerdem Impressum und Datenschutz, bekommt **einen Artikel** mit der Klasse `sec seite`:
- Text: Überschrift 1 (Seitenname), Einleitungsabsatz, danach beliebiger Inhalt mit h2, h3, Absätzen und Listen
- optional ein Hyperlink `/#kontakt` „Termin vereinbaren“ · Klasse `btn`

Tipp: Lege eine Seite fertig an und kopiere sie dann.

---

## 9. CSS-Klassen – Übersicht

| Klasse | Wo | Wirkung |
|---|---|---|
| `sec` | Artikel | Abstand oben/unten, Inhalt zentriert (max. 1200 px) |
| `linie` | Artikel | Doppelte Leitlinie links mit Punkt (wie im Logo) |
| `stage` | Artikel | Bühne mit Hintergrundbild (erstes Bild mit Klasse `bg`) |
| `hero`, `human`, `city`, `themen`, `legacy`, `about`, `karriere`, `kontakt`, `seite` | Artikel | abschnittsspezifische Gestaltung |
| `full` | Element | läuft über die volle Breite |
| `bg` | Bild in `stage` | Hintergrundbild der Bühne |
| `label` / `label hell` | Text | kleine Überzeile mit Logo-Marke (hell = auf dunklem Bild) |
| `btn` / `link` / `link hell` | Hyperlink | Button bzw. unterstrichener Link mit Pfeil |
| `spalten` | Element-Gruppe | zwei Spalten |
| `linkliste` | Navigationsmodul | Liste mit Linien und Pfeilen |
| `mosaik` | Galerie | runde Porträts versetzt, mit Ring |
| `lead`, `more` | Text | großer Einleitungstext bzw. Fließtext mit Abständen |
| `jahre` | Text | Kreis-Badge für die fette Zahl |
| `team`, `rund` | Bild | großes Teambild bzw. rundes Porträt mit Ring |
| `halb` | Formularfeld | halbe Breite |
| `klein` | Navigationsmodul im Menü | kleine Schrift |

---

## 10. Gegenüber dem Entwurf geändert

- `<title>` stand im `<body>` und kommt jetzt von Contao aus Seitentitel und Website-Titel.
- Die Logo-Pfade mit Backslash und das doppelte `""` im Footer gibt es nicht mehr, weil das Logo jetzt ein Bild-Element ist.
- „Termin vereinbaren“ springt jetzt zum neuen Abschnitt **Kontakt** (`#kontakt`).
- Der Burger öffnet ein echtes Overlay-Menü.
- Die „Themen“ sind jetzt Links auf Unterseiten, wie die Leistungen.
- Header, Overlay und Footer sind vollständig pflegbar.

## 11. Noch offen (Platzhalter)

- [ ] Adresse, Telefon, E-Mail, Bürozeiten (Kontaktabschnitt und Footer)
- [ ] Empfängeradresse des Formulars
- [ ] Inhalte für Impressum, Datenschutz und die 10 Unterseiten
- [ ] Logo als SVG
- [ ] Linkziele für „Mehr erfahren“ (Über uns, Karriere)
