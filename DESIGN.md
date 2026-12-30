# a xandir, dissected · Designsystem v0.2

Eine Schrift. Vier Farben. Ein Raster. Drei Formen.
Laute Hülle, ruhiger Text. Jede Analyse ist ein Einzelstück – aber nur im Kopf.

---

## 1. Was fest ist und was frei ist

| Fest (Template, nie anfassen)           | Frei (pro Analyse komponiert)                    |
|-----------------------------------------|--------------------------------------------------|
| Kopfzeile, Fußzeile, Navigation         | Akzentfarbe (`--akzent`: rot, blau oder gelb)    |
| Lesekörper: Zeilenmaß, Typo, Abstände   | Komposition im Plakatkopf (Formen, Position)     |
| Analysekopf: vier Fragen (wie sicher, maßstab, quellen, stand) | Kapitelzahl und -titel      |
| Chart- und Tabellenstil                 | Welche Charts, welche Marginalien                |
| Archiv, Startseiten-Logik               | —                                                |

Die Regel: Wenn du merkst, dass du für eine Analyse den Lesekörper ändern willst, ist das
ein Änderungswunsch am System – nicht am Stück.

---

## 2. Tokens

### Farbe
| Token      | Hex       | Rolle                                                  |
|------------|-----------|--------------------------------------------------------|
| `--weiss`  | `#ffffff` | Grund. Immer (im Dunkelmodus `#111111`, siehe Abschnitt Dunkelmodus). |
| `--schwarz`| `#111111` | Text, Linien, Balken. Nie reines `#000`.               |
| `--rot`    | `#d7261e` | Akzent 1                                               |
| `--gelb`   | `#f2c200` | Akzent 2. Als Schrift auf Weiß nur für Nummern und Meta-Labels gelber Stücke (Plakate, Rubrikblock, Archiv), Entscheidung des Autors 14.11.2026 trotz 1,7:1; nie für Lesetext|
| `--ocker`  | `#7a6000` | Lesbares Gelb für Textakzente im Lesekörper gelber Stücke (Kernsatz, Konfidenz, Kapitel- und Fußnotenziffern in № 05), 6,0:1 auf Weiß |
| `--blau`   | `#1b4fa0` | Akzent 3                                               |
| `--grau`   | `#5c5c5c` | Sekundärtext, Bildunterschriften                        |
| `--grau-hell`| `#9a9a9a`| Metadaten, Nummern im Archiv                           |

Pro Analyse gilt genau eine Akzentfarbe (`--akzent`). Sie färbt: Nummer, Kapitelzahlen,
Hypothesen-Balken, Fußnotenziffern, Konfidenz, die aktuelle Säule im Chart, die Plakatfläche.
Die beiden anderen Primärfarben erscheinen nur in den Formen des Kopfes.

### Schrift
- **Jost** (Google Fonts, offene Futura-Nachfolgerin). Gewichte 400 / 500 / 700. Nichts anderes.
- Titel: 700, Versalien, `line-height .95`, `letter-spacing -.01em`, max. 14 Zeichen breit.
- Meta, Navigation, Kapitel, Tabellenköpfe: 12–13 px, Kleinschreibung, `letter-spacing .2em`.
- Lesetext: 17 px, 400, `line-height 1.7`, normale Rechtschreibung. Im Artikel füllt er sein Rasterfeld
  (750 px, in Jost 90 bis 96 Zeichen je Zeile). Textseiten ohne Randspalte bleiben bei `--mass` (64ch, in Jost rund 80 Zeichen).
- Zahlen: immer `tabular-nums`.
- Untertitel und Bildunterschriften in normaler Rechtschreibung – Kleinschreibung nur für Labels.

### Raster
- Seitenbreite 1120 px, Seitenrand 40 px, Grundmodul 40 px.
- Startseite: Plakat 3 : 2 (Text : Komposition), Vorgänger 1 : 1 : 1.
- Artikel: Lesekörper 3 : 1 (Text : Marginalie). Analysekopf 1 : 1. Seit 23.12.2026 füllen Text, Grafiken und Einspruch
  das Textfeld bis zur Kante (ein Maß statt zwei: vorher endete der Text bei 64ch, 97 px vor der Rasterkante).
  Grafiken wachsen per `width:100%` mit, auch über die Breite ihres `width`-Attributs hinaus.
- Archiv: 1 : 3 (Filter : Liste).
- Linien: 3 px für Strukturkanten (unter Kopfzeile, unter Plakat, über Fußzeile),
  1 px für Innenkanten, `#ddd` für Tabellenzeilen.

### Formen
Kreis, Quadrat, Dreieck, Balken. Heute rein gestalterisch; sobald Rubriken entstehen,
werden sie zu Rubrikzeichen (siehe 6).

---

## 3. Den Plakatkopf komponieren

Jede Analyse bringt drei Dinge mit:

```html
<section class="plakat" style="--akzent:var(--rot)">          <!-- 1. Akzentfarbe -->
  <div class="plakat__text"> … meta, titel, untertitel … </div>
  <a class="komposition" href="…">                              <!-- 2. Komposition -->
    <span class="form form--kreis gelb"   style="width:260px;height:260px;top:40px;right:-70px"></span>
    <span class="form form--quadrat blau" style="width:90px;height:150px;bottom:0;left:0"></span>
    <span class="form form--balken schwarz" style="width:100%;height:14px;top:0;left:0"></span>
  </a>
</section>
```

Regeln für gute Kompositionen (aus den Bauhaus-Plakaten abgeleitet):
- **Zwei bis vier Formen**, nicht mehr. Eine dominiert (mind. 60 % der Fläche berühren).
- **Anschnitt**: mindestens eine Form läuft über den Rand hinaus (negative `top/right/bottom/left`).
- **Kontrast der Größen**: die größte Form ist mindestens dreimal so groß wie die kleinste.
- **Drei Farben plus Schwarz, nie Weiß als Form** – Weiß ist der Grund.
- Der Artikel-Kopf (`.analysekopf__farbe`) wiederholt die Komposition kleiner, mit denselben
  Formen. So erkennt man das Stück auf der Startseite wieder.

Drei Grundmuster, die immer funktionieren:
1. *Der große Kreis* – ein Kreis gelb oder blau, angeschnitten rechts oben, ein kleines Quadrat links unten.
2. *Die Diagonale* – ein schwarzer Balken, `transform:rotate(-12deg)`, ein Kreis darüber, ein Quadrat darunter.
3. *Das Raster* – drei gleich große Quadrate in drei Farben, versetzt im 40-px-Modul.

---

## 4. Der Analysekopf (Pflichtfelder)

Der Kopf ist ein Prüfzettel (seit 23.12.2026, zuerst in № 06, danach in allen Artikeln). Er beantwortet vier Fragen,
die einander ausschließen und zusammen alles abdecken. In jeder Zeile steht der Name links und der Wert rechts,
in einfachen Wörtern statt Fachwörtern.

| Frage      | englisch     | Feld im Entwurf  | Inhalt                                                            |
|------------|--------------|------------------|-------------------------------------------------------------------|
| wie sicher | how certain  | konfidenz        | Aussagen: belegt bis offen (Stufe), hergeleitet (eigene Art)      |
| maßstab    | yardstick    | methode          | woran gemessen wird; der Wert ist eine Anzahl                     |
| quellen    | sources      | daten            | worauf sich der Text stützt, nach Art; der Wert ist eine Anzahl   |
| stand      | status       | stand, nachtrag  | Kalenderblätter in zeitlicher Folge                               |

Dazu im Text als erstes Element die **Hypothese** (ein Satz, `.hypothese`).
Die Kapitel sind nummeriert, weil eine Analyse eine Reihenfolge hat: Befund → Zerlegung → Bedeutung.

Regeln (Klassen in `styles.css`, Abschnitt „Kopf als Prüfzettel“):

- Markup: `div.analysekopf__daten.analysekopf__daten--zettel` mit zwei `dl.analysekopf__spalte`. Links wie sicher und
  maßstab, rechts quellen und stand. Die linke Spalte ist die breitere, weil dort ausgeschriebene Aussagen stehen:
  unter 1000 px 4 : 3, ab 1000 px 3 : 2, ab 1100 px bekommt die rechte Spalte fest 196 px (so viel brauchen drei
  Kalenderblätter nebeneinander)
- Überschriften (`dt`) und Werte in der Akzentfarbe (`--a`), Bezeichnungen grau. Gelbe Stücke (Rubrik gesellschaft)
  setzen `--a` in der Seite auf `--ocker`, weil Gelb auf Weiß als Schrift nicht lesbar ist
- je Zeile der Name links und der Wert rechts (`ul.werte`, Wert als `span.wert`)
- der Name nennt die Aussage, die bewertet oder gezählt wird, mit konkreten Namen statt Oberbegriffen („Stimmen für
  Infantino“ statt „Mehrheit“, „Vergleich mit Mafia und IOC“ statt „Vergleich“). Prüfstein: Versteht die Zeile, wer
  den Artikel nicht kennt? Verständlichkeit geht vor Kopfhöhe
- wie sicher: vier Stufen auf drei Quadraten (`span.skala__wert`): belegt 3, gestützt 2, dünn 1, offen 0 (englisch
  documented, supported, thin, open). Sie sagen, wie gut die Quellen eine Tatsache tragen. Was der Autor aus den
  Fakten ableitet (Wertung, Schätzung, Schluss, Vergleich), ist keine Stufe darunter, sondern eine andere Art von
  Aussage: hergeleitet (englisch inferred), mit eigenem Zeichen, einer Raute (`span.skala__zeichen`). Darunter die
  Legende (`p.skala__legende`). Sie nennt immer alle vier Stufen und die Raute, auch wenn der Artikel nicht alle
  braucht (seit 30.12.2026). Quadrate bedeuten im Kopf nur das. Die früheren Namen: hoch = belegt, mittel =
  gestützt, Lesart und Deutung (bis 26.12.2026 als ein Quadrat von dreien) = hergeleitet
- maßstab und quellen: der Wert ist eine Anzahl. Gezählt wird, was die Seite selbst nennt; was sie nicht hergibt,
  bleibt aus dem Kopf und steht unter „methodik und quellen“
- stand: Kalenderblätter in zeitlicher Folge (`ol.blaetter`), gefüllt (`li.an`) heißt vergangen, offen heißt kommt
  noch. Mögliche Blätter: Datenstand (wenn die Seite ihn nennt), erschienen, letzte Änderung, Fortsetzung, bei einem
  Nachtrag davor der Vorgänger, danach der nächste Messpunkt. Ab 1100 px nebeneinander, darunter untereinander
- Zeile über dem Titel ohne Trennpunkte (`p.meta.meta--formen`, jede Angabe ein `span`): zwischen den Angaben ein
  gelbes Quadrat von 5 px. Auf gelbem Farbfeld (Rubrik gesellschaft) setzt `--form` am Absatz Rot.
  Die Zeile liegt über den Formen des Kopfs. Sitzt oben rechts eine Form, hält `--frei` (unter 1100 px: `--frei-schmal`)
  am Absatz den Platz frei, und die Zeile bricht vorher um. Steht unter dem Titel ein Untertitel und unten rechts eine
  Form, hält `--frei-unten` am Farbfeld (`div.analysekopf__farbe`) unter 1100 px den Platz darunter frei
- Schrift auf der Farbfläche (`div.analysekopf__farbe`: Zeile über dem Titel, Titel, Untertitel) tauscht nicht mit dem
  Modus, weil die Fläche nicht tauscht: hell wie dunkel weiß auf Blau (7,9 : 1) und Rot (5,0 : 1), schwarz `#111` auf
  Gelb (11,2 : 1). `styles.css` leitet die Farbe aus der Helligkeit der Akzentfarbe ab (`--auf-farbe`), eine Angabe je
  Seite ist nicht nötig; die Regel ist stärker als die Farbangaben in den Stilblöcken von № 04 und № 05. Browser ohne
  relative Farben (vor 2024) behalten den Tausch. Die Zeile über dem Titel ist voll deckend, 13 px, Stärke 500, die
  Nummer fett. Zuerst in № 06 erprobt (v29); № 06 trägt dieselben Werte noch im eigenen `<style>`-Block
- Schrift steht nie auf einer Form, auf der sie nicht lesbar ist. Schwarze Formen tauschen weiter mit dem Modus: Im
  dunklen Modus sind sie weiß wie die Schrift auf Blau und Rot, im hellen schwarz wie die Schrift auf Gelb. Geprüft
  wird je Kopf von 320 bis 1920 px in beiden Modi. Ausgewichen wird mit `--frei`, `--frei-schmal` und `--frei-unten`
  (№ 03 deutsch: `--frei-unten:80px`, sonst läuft der Titel am Handy über das Quadrat). Eine Linie neben dem Text
  hängt am Seitenrand (`left:calc(var(--rand) - 8px)`, № 01), damit sie am Handy nicht durch die Buchstaben läuft.
  Der Untertitel von № 03 englisch ist 36 statt 40 Zeichen breit, sonst läuft er zwischen 1100 und 1134 px unter das
  Quadrat
- die Zeile über dem Titel steht ab 1100 px in einer Zeile. Passt sie neben einer Form oben rechts nicht, nimmt
  `--sperrung` am Absatz die Sperrung zurück (Vorgabe `.2em`, wirkt ab 761 px; № 04: `.14em`), statt das Datum allein
  in eine zweite Zeile zu schieben. Zwischen 1000 und 1098 px bricht die Zeile von № 04 weiter vor dem Datum um, das
  war schon mit 12 px so
- „methodik und quellen“ als kurze Liste: `ul.feldliste.methodik` statt `p.methodik`, jeder Punkt beginnt mit einem
  Stichwort (`b`, mit Doppelpunkt). Beginnt der Satz schon mit seinem Stichwort, wird der Satzanfang zum Stichwort.
  Eine Aufzählung von Quellen steht als Unterliste im Punkt (`ul.feldliste`, bisher № 01). In allen Artikeln seit
  23.12.2026; № 04 hat keinen solchen Absatz, dort steht die „Aufbauanleitung“
- Randnotizen nennen nur die Quelle, je Quelle ein Listenpunkt (`div.marginalie` mit `ul.feldliste`, eine einzelne
  Quelle bleibt `p.marginalie`); der Artikel trägt dann die Klasse `randlisten` (Ziffer in eigener Zeile). So in
  № 01, 02, 03 und 06; № 05 hat Literaturangaben mit Zitat und Vorbehalt
- Keine Trennpunkte im Fluss, kein Punkt am Ende eines Listenpunkts

№ 04 ist ein Dashboard: Der Prüfzettel steht dort nicht neben dem Titel, sondern im Abschnitt „Wie ist das gebaut?“.
Die Klasse `legende` gehört dort den Diagrammen (ein Skript füllt jedes Element dieser Klasse), deshalb heißt die
Legende der Skala `skala__legende`.

Übergang (Stand 23.12.2026): № 06 trägt dieselben Regeln noch im eigenen `<style>`-Block und nennt die Legende
`p.legende` (in `styles.css` als zweiter Name erhalten). Die Fassung davor (Angaben als Listen, links konfidenz und
stand, rechts daten und methode, Klasse `analysekopf__daten--spalten`) steht noch in `styles.css`, bis keine Seite
sie mehr benutzt.

Probe in № 06 (seit 23.12.2026). Die folgenden Regeln stehen im `<style>` der jeweiligen Seite, nicht in `styles.css`,
und gelten noch nicht für die anderen Artikel:

- Link in einer Kapitelüberschrift, im Vorspann und im Fließtext (`.artikel__text :is(h2,p) a`): `--ocker` (dunkel das
  Markengelb, hell Ocker), beim Überfahren die Akzentfarbe. Ohne die Regel erbt er die Schriftfarbe und ist nicht als Link
  zu erkennen
- weiße Schrift steht nie auf dem gelben Kreis (1,7 : 1): zwischen 761 und 1199 px bricht der Titel in zwei Zeilen
  (`max-width:6em`, Zeilenhöhe 1,05, damit die Punkte des Ü die Zeile darüber nicht berühren), bis 1049 px hält die
  Zeile über dem Titel rechts 150 px frei. Ab 1200 px einzeilig wie bisher
- Verweis auf eine Aussage in einem anderen Artikel zeigt auf den Satz, nicht auf die Seite: Sprungmarke
  `span.stelle` mit `id` um den Satz (bisher in № 01: `#keine-formsache`), `scroll-margin-top:30vh`; beim Ansprung
  (`:target`) gelb hinterlegt mit schwarzer Schrift, sonst unsichtbar. Die Regel steht im `<style>` der Zielseite

Randnotizen nennen nur die Quelle (Medium, Datum), je Quelle ein Listenpunkt (`ul.feldliste` in `div.marginalie`,
am Artikel die Klasse `randlisten`). Dazu bleiben nur Originalzitate, die der Text nicht wörtlich hat, Vorbehalte zur
Quelle und Fundstellen. Die Ziffern laufen in Lesereihenfolge von 1 an.

---

## 5. Charts und Tabellen

Vorlage: `charts/zentrum-anteil.svg`. Standard (Isotype/Neurath statt Dashboard):
- Flächen: schwarz, ein Wert in `--akzent` (der, um den es geht). Keine Farbverläufe, keine Schatten.
- Nur die Nullinie (2 px schwarz). Keine Gitterlinien, kein Rahmen, keine Y-Achse – Werte stehen am Balken.
- Schrift Jost, Labels 12 px grau, Werte 12 px 500 schwarz.
- Eine Anmerkung im Chart erlaubt (gestrichelt, `--akzent`), z. B. der Tiefpunkt.
- SVG, `viewBox 640 × 300` für Vollbreite, 640 × 200 für Nebencharts. Kein PNG.
- Erzeugung: matplotlib mit festem Theme (kommt als `charts/theme.py`), Export als SVG,
  danach nichts mehr von Hand anfassen.

Tabellen: nur horizontale Linien, Zahlen rechtsbündig mit Tabellenziffern, Kopf klein und gesperrt,
die entscheidende Zeile `.hervor`.

---

## 6. Rubriken – die Tür, die offen bleibt

Heute: Jede Analyse hat ein Thema-Wort (fußball, bildung, governance …) und ein Zeichen.
Ab ~15 Analysen: Thema-Wörter zu 3–5 Rubriken bündeln, jeder Rubrik ein Zeichen zuweisen
(Kreis, Quadrat, Dreieck, Balken, Halbkreis). Das Zeichen erscheint dann in Vorgänger-Leiste,
Archivfilter und Analysekopf. Farben bleiben pro Stück frei – so kollidiert Rubrik nie mit Akzent.

Themenseiten (seit 23.12.2026): Eine Themenseite bündelt die Analysen zu einem Gegenstand, der in mehreren Stücken
vorkommt. Die erste ist `de/fussballverbaende.html` (FIFA, UEFA, DFB): Titel, drei Sätze Einstieg, darunter je Verband
eine Spalte im Raster des Archivs. Jede Zeile sagt, was die Analyse zu genau diesem Verband enthält; eine Analyse darf in
mehreren Spalten stehen. Verlinkt ist die Seite vom Themenwort „fußball“ in der Zeile über dem Titel von № 01, 03 und 06
(in № 06 über `THEMENSEITE` im Bauskript; Stil `.analysekopf__farbe .meta a` in `styles.css`) und vom Eintrag „thema“ in
der Rubrik sport des Archivs. Seit 25.12.2026 steht derselbe Eintrag als letzte Kachel in der Rubrik sport beider
Startseiten; er zählt bei der Grenze von drei Kacheln je Rubrik nicht mit. Erscheint eine neue Analyse zu einem der Verbände: Eintrag in der passenden Spalte ergänzen,
die Zahl im Einstieg („Drei Analysen“), die Beschreibung und die Liste im JSON-LD (`mainEntity`) mitziehen und das
Themenwort im Kopf der neuen Analyse verlinken. Die Seite gibt es nur deutsch; `hreflang` de und x-default zeigen auf sie
selbst. Die englischen Fassungen verlinken seit 25.12.2026 auf die deutsche Seite und sagen das dazu: das Themenwort
„football“ im Kopf von no. 01 und no. 03 (`hreflang="de"`, `title` mit „in German“) und die Kachel „topic · in german“
auf der englischen Startseite.

Seite zur Mafia-Skala (seit 25.12.2026): `de/mafia-skala.html` ist die Nachschlageseite zum Raster aus № 01: fünf
Merkmale mit Gewicht, die Rechnung, die Grafik aus № 01 (`charts/001-skala.de.svg`) und eine Tabelle mit den Einzelwerten
K1 bis K5 aller neun Verbände, dazu Grenzen, Fortschreibung, Quellen und ein Zitiervorschlag. Sie ist als `Dataset`
ausgezeichnet und nur deutsch. Die Zahlen stammen aus der Datenbasis des Autors (Excel, nicht im Repo) und stehen auf dem
Stand von № 01 (28.08.2026); spätere Änderungen stehen unter „fortschreibung“ und nicht in der Tabelle. Ändert eine
Analyse einen Wert: Zeile unter „fortschreibung“ ergänzen, `dateModified` im JSON-LD mitziehen und entscheiden, ob Tabelle,
Grafik, Beschreibung und der Einstieg der Themenseite („85“, „46“) auf den neuen Stand gehen. Verlinkt ist die Seite aus
der Unterschrift von Abb. 3 in № 01, aus № 06 (erste Nennung der fünf Merkmale, Regel `SKALA_ANKER` im Bauskript) und aus
dem Einstieg der Themenseite; sie selbst verweist auf № 01, № 06 und die Themenseite.

---

## 7. Sprachen

Jede Analyse erscheint in jeder Sprache der Seite. Struktur: ein Ordner pro Sprache
(`/de/`, `/en/`, später `/fr/` …), darin dieselben Seiten mit übersetzten Dateinamen
(`archiv.html` / `archive.html`). Gemeinsam bleiben `styles.css`, `marginalien.js`, `fonts/`, `charts/`.

- Marke, Nummerierung, Akzentfarbe und Komposition sind in allen Sprachen identisch – nur Text wechselt.
- Charts existieren pro Sprache (`001-titel.de.svg`, `001-title.en.svg`), erzeugt aus demselben Aufruf mit übersetzten Labels.
- Jede Seite trägt `hreflang`-Links auf ihre Schwesterfassungen und den Sprachwechsel `de · en` in der Kopfzeile.
- Die Wurzel `index.html` leitet fest auf `/de/index.html` (seit 23.12.2026, vorher Weiche nach Browsersprache: Googlebot meldet Englisch und rechnete die Wurzel samt ihren Links der englischen Startseite zu). Die Sprache wählt der Leser am Schalter `de · en`.
- Neue Sprache: Ordner anlegen, Sprachkürzel in `index.html` (Wurzel) und in alle Sprachwechsel eintragen, Impressum/Datenschutz übersetzen (deutsche Fassung bleibt rechtlich maßgeblich).

## 8. Einspruch – die Rückkopplung als Designelement

Unter jeder Analyse steht der Seziertisch: die Sektion `einspruch` / `objections`.
Drei Prinzipien, die Trolling strukturell ausschließen (nicht anonym, nicht sofort, nicht ungeprüft):

1. **Form erzwingt Methode.** Ein Einspruch hat dieselbe Struktur wie eine Analyse:
   Aussage → Einwand → Beleg. Der `mailto:`-Link belegt Betreff und Körper vor. Kein Drittanbieter.
2. **Kuratierte Veröffentlichung.** Einsprüche erscheinen zeitversetzt, mit Replik, als Paar
   (`.einspruch__paar`: links Einwand, rechts Replik am Akzentbalken). Regel auf der Seite:
   Der stärkste Einwand wird immer veröffentlicht.
3. **Sichtbare Konsequenz.** Trifft ein Einwand, bekommt die Replik das Tag „hat die analyse geändert",
   der Analysekopf einen neuen Stand, die Konfidenz ggf. eine Stufe tiefer. Der Leser sieht,
   dass er den Autor seziert hat.

Später, wenn Diskussion außerhalb entsteht: Webmentions (Bluesky/Mastodon) als zweite Spalte
unter der Sektion; giscus nur, falls das Publikum GitHub-affin ist. Nie: Disqus, anonyme Sofort-Kommentare.

## 9. Überführung nach Astro

```
src/
  layouts/Analyse.astro        ← Kopfzeile, Analysekopf, Lesekörper-Grid, Fußzeile
  components/Plakat.astro      ← nimmt akzent + slot für die Formen
  components/Chart.astro       ← bindet SVG ein, setzt figure/figcaption
  i18n/de.json, en.json        ← alle UI-Strings (archiv, daten, konfidenz …)
  content/analysen/de/012-zentrum.md
  content/analysen/en/012-centre.md
  styles/global.css            ← = styles.css
astro.config: i18n { defaultLocale: "en", locales: ["de","en"] }
```

Frontmatter je Analyse:

```yaml
nummer: 12
titel: Das Zentrum kehrt zurück
untertitel: Passquoten in der Bundesliga 2015–2026 – und warum das Pressing der eigentliche Treiber ist.
thema: fußball
datum: 2026-08-27
akzent: rot
daten: "FBref, Opta · 2015/16 – 2025/26"
methode: "Zonenmodell 3 × 3 · Passherkunft, nicht Ziel"
konfidenz: hoch
hypothese: Der Anteil zentraler Pässe steigt seit 2019 wieder – nicht wegen Taktikmoden, sondern wegen des Pressings.
komposition:
  - {form: kreis, farbe: gelb, w: 260, h: 260, top: 40, right: -70}
  - {form: quadrat, farbe: blau, w: 90, h: 150, bottom: 0, left: 0}
  - {form: balken, farbe: schwarz, w: "100%", h: 14, top: 0, left: 0}
```

Startseite = neueste Analyse als Plakat + die drei davor. Archiv = alle, absteigend.
Marginalien: im Prototyp mit `margin-top` von Hand gesetzt; in Astro über ein kleines Script,
das jede Marginalie an ihrem `<sup class="ref">` ausrichtet (oder Tufte-CSS-Sidenotes übernehmen).

Hosting: GitHub Pages über Actions, eigene Domain später per CNAME.
Impressum und Datenschutz als statische Seiten – Pflicht bei regelmäßig redaktionellem Inhalt.

## Dunkelmodus (seit 18.10.2026)

Schalter (`button.modus`, `role="switch"`) rechts in der Kopfzeile jeder Seite. Seit 22.11.2026 mit Beschriftung links der Schiene:
Sie fragt nach der Laune und bietet den jeweils anderen Modus an (hell: „laune: düster?“, dunkel: „laune: heiter?“, englisch „mood: dark?“ / „mood: bright?“).
Der Text steht nur in `styles.css` (`.modus::before`, je Sprache über `:lang`), nicht im HTML der Seiten. Die Wahl liegt in `localStorage` (`modus` = `hell`/`dunkel`);
ohne Wahl gilt seit 23.12.2026 Dunkel für alle Leser (Nutzerentscheidung; vorher `prefers-color-scheme`), Hell nur nach Wahl am Schalter. Ein Vorab-Skript im `<head>` setzt `data-theme="dark"` vor dem ersten Rendern.
Seit 22.11.2026 gilt eine einzige Regel: Weiß und Schwarz tauschen exakt und überall, ohne Ausnahme für Plakate, Köpfe oder Diagramme
(Nutzerentscheidung, ersetzt die gedämpfte Schrift `#c4c4c4` auf `#161616` vom 18.10.2026).
Farbsatz in `styles.css` unter `:root[data-theme="dark"]`: Grund `#111111`, Schrift, Linien und Formen `#ffffff`,
Sekundärtext `#9a9a9a`, Metadaten `#777`, Ocker → Gelb. Textakzente werden per `color-mix` zu 40 % mit Weiß aufgehellt,
die Farbflächen der Plakate und Rubrikköpfe behalten Rot, Gelb, Blau.
Schwarze Balken, Quadrate und Linien der Plakate und Köpfe werden weiß, weiße Schrift auf einem Balken wird schwarz
(„im entwurf“). Ausnahme seit 23.12.2026: Auf einer Farbfläche tauscht die Schrift nicht, weder im Artikelkopf
(Zeile über dem Titel, Titel, Untertitel; Abschnitt 4) noch im Rubrikkopf von Startseite und Archiv (Rubrikname, `--rubrik-kopf-text` in `rubriken.css`):
weiß auf Blau und Rot, schwarz auf Gelb, hell wie dunkel. Die Fläche behält ihre Farbe,
also behält die Schrift darauf ihre. Vorher stand im dunklen Modus Schwarz auf Blau (2,4 : 1) und Rot (3,8 : 1), im hellen Weiß auf Gelb (1,7 : 1). Statische Grafiken haben dunkle Zwillinge
(`charts/dunkel.py` schreibt zu jeder `*.svg` eine `*.dunkel.svg` nach fester Farbtabelle); das Bild trägt `data-dunkel="…dunkel.svg"`,
das Schalter-Skript tauscht die Quelle. Bilder ohne Zwilling liegen auf weißen Kacheln. Neue Grafik: `dunkel.py` laufen lassen, Attribut setzen.
Das Dashboard № 04 hat ein eigenes dunkles Farbsystem (Etappe 3).

### Alltagsgrau (22.11. bis 23.12.2026, entfernt)

Der Graupelschauer beim Stillhalten ist auf Wunsch des Autors ersatzlos entfernt (Skript, Stilblock, Einbindung auf allen Seiten).
