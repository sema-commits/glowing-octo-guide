# Sale-Playbook — So rollt Glow25 einen Sale aus

> **Das kanonische Dokument.** Es beschreibt, wie aus einer Sale-Spec (Name, Code, Rabatt, Zeitraum, Goodie) ein komplettes 360°-Kampagnen-Paket wird — extrahiert aus der Summer-Glow-Sale-Kampagne (Juli 2026).
> Zielgruppe: ein Claude-Agent, der in einer künftigen Session einen neuen Sale (z. B. Halloween) baut, und Rafael, der es liest.
>
> **Referenz-Implementierung:** alle Dateien in diesem Repo (`~/Desktop/Frenk/summer-glow-sale/`).
> **Kanon-Quellen:** `docs/nav-footer-kanon.md` (Nav/Footer, byte-identisch übernehmen), `docs/site-map.md` (Preisliste + Asset-Herkunft), `docs/design-kit.md` (Tokens), `docs/campaign-brief.md` (Beispiel-Spec).

---

## 0. Wie dieses Playbook benutzt wird

**Prinzip: Spec rein → Paket raus.**

1. **Spec einsammeln.** Bevor irgendetwas gebaut wird, müssen alle Werte des Variablen-Registers (unten) gefüllt sein. Fehlt ein Wert, bei Rafael nachfragen — nie raten. Die Schritt-für-Schritt-Bedienung (Reihenfolge, Prompts, Übergaben) steht in `docs/sale-builder-anleitung.md`; dieses Playbook ist das Regelwerk dahinter. Startpunkt im Wizard ist meist ein **Best-Practice-Preset** („Schritt 0" in `sale-wizard.html`, Pflege siehe Anleitung 1.2) — Presets sind vorbefüllte Masken-Zustände, die Spec bleibt die Single Source of Truth.
2. **Muster kopieren, Werte tauschen.** Ein Sale ist ein **Layer über dem normalen Shop, nie ein Umbau**. Konstant sind Dramaturgie, Mechanik-Logik und Anzeige-Konventionen; variabel sind nur die Werte im Register. Beim Nachbau die Summer-Glow-Dateien als Struktur-Vorlage nehmen und ausschließlich die `{{VARIABLEN}}` ersetzen.
3. **Nichts weglassen, nichts umsortieren.** Sektionsfolgen, Pflicht-Bausteine und Regelketten in diesem Dokument sind verbindlich. Abweichungen nur auf explizite Anweisung von Rafael.
4. **Alles flaggen, nichts entschärfen.** Ungeprüfte Zahlen, Claims und Beispiel-Testimonials bleiben in stärkster Formulierung stehen und bekommen einen `FLAG:`-HTML-Kommentar (Abschnitt 3 + 9).

### Variablen-Register (pro Sale zu füllen)

| Variable | Bedeutung | Demo-Wert (Summer Glow) |
|---|---|---|
| `{{SALE_NAME}}` | Kampagnenname | Summer Glow Sale / „Glow Days" |
| `{{SALE_TYP}}` | Sale-Typ aus `sale.typ`: `themen` / `flash` / `produkt` — definiert der Wizard; Feld fehlt → `themen` (Abschnitt 0.5) | themen |
| `{{KAMPAGNEN_CLAIM}}` | Hero-Claim | „Your Summer, Your Glow." |
| `{{COPY_LEAD}}` | Der Eröffnungssatz (LP1-Hero-Lead, Mail-1-Einstieg, Meta-Ad Primary Text); leer → selbst formulieren + FLAG:COPY | „Zum ersten Mal überhaupt: 25 % auf ALLES. …" |
| `{{SALE_CODE}}` | Rabattcode — **in jedem Modus optional**: leer = Preise direkt gesenkt, KEINE Code-Kommunikation (Anleitung-Mapping `sale.code`) | SUMMER25 |
| `{{RABATT_MODUS}}` | Rabatt-Modus: `sitewide` / `staffeln_only` / `selektiv` (Abschnitt 4.0) | sitewide |
| `{{RABATT_PROZENT}}` | Site-wide- bzw. Standard-Rabatt (entfällt bei `staffeln_only`) | 25 |
| `{{SALE_START}}` / `{{SALE_ENDE}}` | Erster/letzter Sale-Tag | 16.7. / 22.7.2026 |
| `{{SALE_ZEITRAUM}}` | Anzeige-Zeitraum | 16.–22. Juli |
| `{{SALE_DEADLINE_ISO}}` | Fixe Deadline inkl. Offset | `2026-07-22T23:59:59+02:00` |
| `{{VERLAENGERUNG_ENDE}}` | Letzter Tag der geplanten Verlängerung (aus `sale.verlaengerung.ende`; Key fehlt = keine Verlängerung) | Summer Glow: keine |
| `{{VERLAENGERUNG_ZEITRAUM}}` | Anzeige-Zeitraum der Verlängerung (= `ende+1` bis `verlaengerung.ende`) | Summer Glow: keine |
| `{{MOV_EUR}}` / `{{MOV_CENT}}` | Mindestbestellwert (vor Rabatt) | 30 € / 3000 |
| `{{GOODIE_LISTE}}` | Alle Goodies aus `goodies.liste` — je Eintrag ein GWP-Muster mit eigenem Zeitfenster (Abschnitt 5.0) | 1× Beauty Bag (finale, Überraschung) |
| `{{GROESSEN}}` | Größen je Produkt aus `produkte[].groessen` — Preis + `im_sale` je Größe (Abschnitt 4.8) | 450 g im Sale / 225 g regulär |
| `{{BUNDLE_HERO_LISTE}}` | Bundles mit `hero_feature: true` — Feature-Plätze + LP-Prioritäts-Regel (Abschnitt 4.8) | Summer Bundle |
| `{{GWP_NAME}}` | Goodie (Gift with Purchase) — je Eintrag der `{{GOODIE_LISTE}}` | Beauty Bag |
| `{{GWP_WERT_EUR}}` | Ausgewiesener Goodie-Wert | 14,99 € |
| `{{GWP_SCHWELLE_EUR}}` / `{{GWP_SCHWELLE_CENT}}` | GWP-Schwelle (nach Rabatt) | 79 € / 7900 |
| `{{GWP_START_ISO}}` / `{{GWP_START}}` | Finale-Start | `2026-07-20T00:00:00+02:00` / 20.7. |
| `{{GWP_TAGE}}` | Länge des Finale-Fensters | 3 Tage |
| `{{GWP_REVEAL_TAG}}` | Tag der Reveal-Mail | Tag 5 (Mo), 08:00 |
| `{{GWP_STUECKZAHL}}` | Echte Limitierung | „gut 5.000 Stück für den Hauptmarkt" |
| `{{GWP_INHALT}}` | Was im Goodie steckt (Reveal-Mail, Cart-GWP-Karte, Care-Makro) | „Beauty Bag mit Mini-Grössen und Sommer-Essentials" (FLAG:FAKTEN) |
| `{{GWP_SLOGAN}}` | Geschenk-Slogan | „Wherever summer takes you, take your glow with you" |
| `{{GWP_SCHWELLEN_JE_MARKT}}` | Schwellen-Tabelle pro Land | DE 79 / NL 64 / FR 69 / IT 59 |
| `{{CHF_SCHWELLE}}` | Goodie-Schwelle für CH in CHF (aus `goodies.liste[].schwellen_chf`) | leer → 1:1 aus EUR übernehmen (79 CHF) |
| `{{FINALE_SPECIALS}}` | Zeitgesteuerte Finale-Specials (aus `offer.finale.specials`, Abschnitt 5.6) | Summer Glow: keine (GWP kommt aus `goodies`) |
| `{{FINALE_ENTFALLEN}}` | Angebote, die im Finale wegfallen (aus `offer.finale.entfallen`) | Summer Glow: keine |
| `{{FINALE_RABATT}}` | Geänderter Rabatt in der Finale-Phase (aus `offer.finale.rabatt_neu`, `null` = unverändert) | Summer Glow: null |
| `{{SALE_FARBE}}` / `{{SALE_TINT_FARBE}}` | CSS-Tokens `--sale`/`--sale-tint` | `#b00023` / `#fbe7e7` |
| `{{AKZENT_EMOJI}}` | Kampagnen-Emoji | ☀️ |
| `{{KAMPAGNEN_MOTIV}}` | Visuelles Motiv-System | Postkarten + Briefmarken + Koffer |
| `{{KAMPAGNEN_GRADIENT_FARBEN}}` | Farben der 3 Stimmungs-Verläufe | gold-light→cream etc. |
| `{{CAPTION_TONALITAET}}` | Ton der Bildunterschriften | „Liebe Grüße aus deinem Sommer" |
| `{{KERN_HOOK}}` / `{{PROBLEM_HOOK}}` | Ehrlicher saisonaler Kaufgrund | „UV-Strahlen sind der größte Feind deines Kollagens" |
| `{{FEIND_1..3}}` | Die 3 Feinde der Problem-Sektion | UV / Chlor-Salz / Schwitzen |
| `{{SAISON}}` | Saison-Begriff | Sommer |
| `{{HELD_PRODUKT}}` | Produkt des Bestseller-Heros | Kollagen Pulver Original |
| `{{PRODUKT_1..4}}` | Die 4 Zickzack-Produkte | Original / Plus / Lemon / Kapseln |
| `{{VARIANTEN_LISTE}}` | Varianten/Geschmäcker je Produkt (PDP-Klone + Flavour-Sektionen) | Kollagen Plus: Lemon, Strawberry, Cheesecake |
| `{{FUELLMENGE}}` | Füllmenge je GRÖSSE (aus `groessen[].fuellmenge`, Basis der Grundpreis-Zeile) | 450 g / 225 g / 75 g (30×2,5 g) |
| `{{GRUNDPREIS}}` | Grundpreis-Zeile je Größe: Sale-Preis ÷ Füllmenge in kg, kaufmännisch | „66,64 € / kg" |
| `{{BUNDLE_NAME}}` | Kuratiertes Sale-Bundle | Summer Bundle |
| `{{STAFFEL_3ER_PROZENT}}` / `{{STAFFEL_6ER_PROZENT}}` | Eingepreiste Staffel-Rabatte | 30 / 35 |
| `{{PREISLISTE}}` / `{{CATALOG_PRODUKTE}}` | Fixierte Preistabelle (Single Source) | `docs/site-map.md` |
| `{{CART_STORAGE_KEY}}` | localStorage-Key (Kampagnen-Präfix) | `sg_cart` |
| `{{VERSAND_FREI_EUR}}` | Versandfrei-Schwelle | lt. Shop |
| `{{AUSNAHMEN_LISTE}}` | Vom Code ausgenommene Artikel | Spar-Abos, Staffelpakete, Bundle |
| `{{ABO_RABATT_M}}` / `{{ABO_RABATT_Q}}` | Abo-Rabattstufen | lt. Shop |
| `{{GARANTIE_TAGE}}` | Geld-zurück-Garantie | lt. Shop |
| `{{VORRAT_LABEL}}` | Tag der größten Staffel | „Sommer-Vorrat" |
| `{{PREIS_PRO_TAG}}` | €/Tag-Anker | „ab X € am Tag — weniger als dein Espresso" |
| `{{AOV_ZIEL}}` | AOV-Ziel der Kampagne | lt. Brief |
| `{{INFLUENCER_RABATT_PROZENT}}` / `{{INFLUENCER_CODE_MUSTER}}` | Creator-Deal | 30 / NAME30 |
| `{{VORNAME_FALLBACK}}` | ESP-Fallback für `{{Vorname}}` | „Glowie" |
| `{{ZIEL_BEGRIFF}}` | Objekt des finalen CTA | „meinen Sommer-Glow" |
| `{{PACKSHOT_ASSET}}` / `{{VIDEO_ASSET}}` | Held-Packshot / Problem-Video | `assets/…` |
| `{{MWST_SATZ}}` | MwSt. der Legal-Zeile | 7 % |
| `{{DIGITAL_BONI}}` | Digitale Boni des Value-Stacks (Name + Wert + Gate, Abschnitt 10.1) | Summer-Glow-Guide 19,90 € (ab 3 Packungen) + Eiskalt-Rezepte-PDF 9,90 € (alle Bestellungen) |
| `{{BONUS_GATE_MENGE}}` | Packungs-Schwelle für den Premium-Bonus (Bonus-Gate) | 3 Packungen (≙ „ab 3 Monaten") |
| `{{STACK_GESAMTWERT}}` | Gesamtwert-Anker des Value-Stacks am Beispielpaket | 128,77 € Finale / 113,78 € Phase 1 (3er Kollagen Plus) |
| `{{FAB_BONUS}}` / `{{FAB_WERT}}` | Fast-Action-Bonus Tag 1 + ausgewiesener Wert | Kollagen Plus Lemon Probierpaket / 9,90 € |
| `{{FAB_KONTINGENT}}` | ECHTE Limitierung des Fast-Action-Bonus | „die ersten 1.000 Bestellungen" |
| `{{GARANTIE_STAFFEL}}` | Geld-zurück-Tage je Paketgröße (10.5) | 60 / 90 / 180 Tage (1/3/6 Monate) |
| `{{WIRK_TIMELINE}}` | Die 4 Stufen der Wirk-Timeline (10.4) | Tag 1 / Woche 4–8 / Monat 3 / Monat 6 |
| `{{VIP_SEGMENT}}` | Early-Access-Segment (10.6) | Top-Glowies (VIP) |
| `{{STUDIEN_ZITAT}}` / `{{STUDIEN_QUELLE}}` | Zitierte Zahl am Kern-Hook + Quelle (10.7) | „bis zu 80 % der sichtbaren Hautalterung durch UV" / Flament et al. 2013 |
| `{{REMINDER_KASKADE}}` | Timing des Sale-Reminder-Funnels (10.8) | 3 Tage / 1 Tag / 8 h vor Ende |
| `{{OTO_PRODUKT}}` / `{{OTO_PREIS}}` | Post-Purchase-Stock-up-Angebot auf danke.html (10.2) | 1× Kollagen Plus / 29,99 € statt 39,99 € |
| `{{MAILS_N}}` | N des Betreff-Zählers `(X/N)` = Anzahl Sale-Tage (10.9) | 7 |

---

## 0.5 Sale-Typen (`{{SALE_TYP}}` — entscheidet Bau-Umfang, Design & LP-Basis)

Das Spec-Feld `sale.typ` ∈ {`themen`, `flash`, `produkt`} **definiert der Wizard**; fehlt das Feld (alte Specs) → als `themen` behandeln. Der Typ ist die ERSTE Weiche vor allem anderen: Er entscheidet, wie viel Bildwelt, wie viele Assets und welche LP-Dramaturgie gebaut werden. Alle übrigen Regeln dieses Playbooks (Preise 4, Gating 5, Flags 3.2, Claims 3.3, Countdown-Ehrlichkeit 3.5) gelten in **jedem** Typ unverändert.

| | **THEMEN-SALE** (`themen`, Default) | **FLASH SALE** (`flash`) | **PRODUKT-SALE (läuft SECRET: nur Mails + Longform-LP, kein Shop-Layer/Ads/Social — Exklusivität als Offer-Bestandteil; Copy-Quellen liegen in docs/produkt-sales/ — vorhandene Quelle wörtlich nutzen statt neu zu texten)** (`produkt`) |
|---|---|---|---|
| Kern-Idee | Wie bisher (Summer-Glow-Muster): ein Anlass/eine Saison ist der ehrliche Kaufgrund ({{KERN_HOOK}}) | **Kein Thema.** Dauer 1 bis mehrere Tage — **Urgency trägt alles** | **EIN Produkt** im Zentrum; die Produkt-Story verkauft, der Sale ist der Anlass |
| Design | Volle Bildwelt: Motiv-System, Kampagnen-Emoji, Stimmungs-Verläufe, Caption-Ton (Abschnitt 6.1) | **Pures Sale-Design:** `--sale`-Rot als Akzent, KEIN Motiv-/Emoji-Theming, keine Stimmungs-Verläufe; **Countdown maximal prominent** (Announcement-Bar + große Countdown-Fläche früh auf jeder Seite) | Themen-Bildwelt optional/reduziert; Fokus auf Packshots + Story-Bilder des einen Produkts |
| Asset-Palette | Volle Palette (Asset-Kanon Abschnitt 1) | **Komprimiert:** LP kann entfallen → Shop-Layer + **3 Mails** (Start / Reminder / Final Hours) + **2 Social Posts**; alles Weitere nur auf explizite Anweisung | Kern-Asset = **Longform-Produkt-Page nach `produkt-sale.html`-Muster** (ersetzt das lp1-Muster); übrige Kanäle nach `kanaele` |
| Dramaturgie | 14-Sektionen-LP1 (Abschnitt 2.6) | Keine Story-Dramaturgie: Offer + Countdown + CTA | **Indirekter Story-Einstieg → Wende → direkter Pitch → Timeline → Proof → Staffel-Angebot NUR dieses Produkts → ERST DANN Bundles → Garantie/FAQ** — Bundles erscheinen NIE vor dem Einzelprodukt-Pitch |
| Rabatt-Modus | frei (Abschnitt 4.0) | meist `sitewide` | typischerweise `selektiv` (nur das eine Produkt + seine Bundles) |
| Besonderes | — | Countdown ist der Held jeder Fläche; kurze Dauer = die Verknappung selbst | **Custom-Versionen geplant** für Kollagen Original, Kollagen Plus, Kollagen Intensiv und Kollagen Balance (je eine eigene `produkt-sale`-Ausprägung) |

Mapping-Details (welche Variablen/Assets je Typ entfallen, Validierung, Bau-Wellen) stehen in `docs/sale-builder-anleitung.md` (Abschnitt 2 + 3).

---

## 1. Asset-Kanon: Was gebaut wird

Ein kompletter Sale besteht aus **diesen Dateien** (Repo-Root, flache HTML-Dateien + `assets/` + `docs/`):

| Datei | Zweck | Zielgruppe | Pflicht-Bausteine (Kurzform) |
|---|---|---|---|
| `<kampagnen-slug>.html` (z. B. `summer-glow-sale.html`) | **Hub**: Übersichtsseite mit allen Kampagnen-Assets als Karten. **Achtung:** NICHT `index.html` — die Root-URL `/` ist per Rewrite in `vercel.json` dem Sale-Wizard vorbehalten. | Intern (Rafael/Team) | Karte pro Asset mit Link + Ein-Satz-Zweck; jede andere Seite trägt den Hub-Chip (fix unten links → Hub-Datei) |
| `homepage.html` | Shop-Homepage **mit Sale-Layer** | Alle | Kampagnen-Hero ersetzt Standard-Hero; Sale-Badges auf allen Kacheln; Mix&Match + GWP-Tease; Review-Wall; Abschluss-CTA mit Sale-Recap; Footer-Sale-Zeile |
| `plp.html` | Sale-Collection (PLP) | Alle | PLP-Hero mit Deadline-Pill; Benefit-Band mit Claims-System; Tile-Grid mit Corner-Badges + `with-code`-Label; Ausnahme-Badges; Finale-CTA |
| `pdp.html` + `pdp-*.html` | Master-PDP + Klone pro Produkt | Alle | Kaufbox mit Toggle Einmalkauf/Abo, Mengen-Staffel, `promo-atc` (Code-Chip + Mini-Countdown), GWP-Lücken-Rechner, Wirkstoff-Claims, Sale-FAQ, Flag-Sammelliste |
| `cart.html` | Warenkorb = **rechnerisches Herz** | Alle | GWP-Progress-Tracker mit Konfetti; JS-CATALOG als Preisquelle; Code vorausgefüllt; Du-sparst-heute-Pill; Markt-Fußnote mit allen Ausnahmen |
| `spar-abo.html` | Abo-Seite mit Sonderargumentation | Abo-Interessierte | „Dein Abo ist der Dauer-Sale"-Umdeutung; ehrliche Vergleichstabelle; Kombi-Move; abweichender Sticky-CTA |
| `bundles.html` | Bundle-Übersicht | Alle | Festpreis-Bundles mit Ausnahme-Kommunikation nach 3-Ebenen-Regel |
| `lp1.html` | **Longform-LP** für Bestandskundinnen (CRM-Traffic) | CRM | 14-Sektionen-Dramaturgie (Abschnitt 2); eigener Cart-Drawer; `?vn=`-Personalisierung; Gamification-Balken; Live-Social-Proof |
| `lp2.html` | **Kurz-LP** für Neukundinnen (Paid/Cold) | Paid | Offer-Fakten-Chips; Trust-Block früh; Bestseller-Grid; verlinkt auf PLP/PDP statt eigenem Drawer |
| `danke.html` | **Post-Purchase-Seite** (Bestellbestätigung + Stock-up-OTO) | Käuferinnen | 6-Schritt-TSL (Abschnitt 10.2): Reaffirm → Future-Pacing → Konsistenz-Risiko → Stock-up-Offer `#angebot` → Savings-Math → Countdown-Close; GWP-Disziplin gilt (P.S. gated) |
| `listicle.html` | **Listicle-Zwischenseite** für warmen Traffic (Advertorial) | Paid (warm) | „5 Gründe …"-Artikel, je Grund 1 Proof-Element, Grund 5 gegated; GENAU EIN CTA → `lp1.html#angebot` (Abschnitt 10.10) |
| `emails.html` | CRM-Sequenz als interne Asset-Seite | Intern → ESP | 8 Kern-Mails (T−1 + 7 Sale-Tage) + Zusatz-Mails (VIP-Mail 1b, Plain-Text-Founder-Mail, Post-Purchase-Trigger — 8.1/10) als Phone-Mockups mit Meta-Panel; Versandplan-Tabelle; Flag-Checkliste |
| `social.html` | Organic-Social-Plan | Intern → Content-Team | 7 Posts mit Visual-Direction, Caption (Hook = Zeile 1), Hashtags, CTA, Story-Elementen |
| `ads.html` | Paid-Ads-Set | Intern → Performance | 3 Meta-Angles, Google-RSA-Set, UTM/Auto-Code-Mechanik, Audience-Ausschlüsse, Testing-Matrix |
| `briefings.html` | Influencer-Briefings | Intern → Creator | Kampagnen-Story, Code-Setup, Do's/Don'ts, Mindest-Deliverables, Markt-Kapitel |
| `influencer-plp.html` | Personalisierte Creator-Shop-Seite | Creator-Community | Hero „<Name>s Auswahl", persönlicher Code (`{{INFLUENCER_CODE_MUSTER}}`, `{{INFLUENCER_RABATT_PROZENT}}` %), Intro-Testimonial, Favoriten-Grid |
| `macros.html` | Care-/Support-Makros | Intern → Customer Care | Ton-Spickzettel, Offer-Fakten-Kasten, Eskalations-Hinweise, Makros je Themenblock |
| `wissenschaft.html`, `ueber-uns.html` | Trust-Seiten mit Sale-Layer | Alle | Kanon-Nav/Footer + Announcement-Bar; Inhalt weitgehend evergreen |
| `docs/campaign-brief.md`, `docs/site-map.md`, `docs/design-kit.md`, `docs/nav-footer-kanon.md` | Quell-Dokumente | Intern | Spec, Preisliste, Tokens, Nav/Footer-Kanon |

**Regel:** Jede kundenseitige Seite trägt die identische Announcement-Bar, den Kanon-Nav/Footer und die Sale-Zeile im Footer. Jede interne Asset-Seite trägt den Hub-Chip und dieselben Countdown-/GWP-Scripts wie die LPs (gleiche Deadline!).

**Hub-Paket (Pflicht-Asset):** Zusätzlich zu den Dateien oben liefert jeder Sale ein Paket ins Hub-Repo (`~/Desktop/Frenk/glow25-hub`) — Sale-Registry `data/sales/<slug>/sale.json` + `spec.json`, E-Mail-Paket `emails.json` + `emails/*.html` sowie Asana-Review-Tasks und den Theme-Repo-`sale-build`. Ohne Hub-Paket kein Review, kein Klaviyo-Push, kein Go-Live über Mission Control. Details und Schema: `docs/sale-builder-anleitung.md` Abschnitt 3.5 sowie `docs/sale-control-kontrakt.md` im Hub-Repo.

---

## 2. Seitentyp-Regeln: Der Sale-Layer pro Seitentyp

### 2.0 Auf JEDER Seite (der Layer selbst)

1. **Announcement-Bar**, sticky top, `z-index:60`, Grund `var(--sale)`, weiß: `{{AKZENT_EMOJI}} {{SALE_NAME}}: {{RABATT_PROZENT}}% auf ALLES mit Code [{{SALE_CODE}} als weißer Chip] — endet in [HH:MM:SS]`. Countdown mit **fixer ISO-Deadline** (`new Date('{{SALE_DEADLINE_ISO}}')`), Format `xT hh:mm:ss` ab 1 Tag Rest, bei 0 stehen bleiben — **nie zurücksetzen, nie Evergreen-Fake**. Unter 540 px: Fließtext ausblenden, Code + Uhr bleiben. Topbar per JS exakt unter die Bar setzen (`tb.style.top = bar.offsetHeight`, resize-Listener).
2. **Kanon-Nav + Kanon-Footer** aus `docs/nav-footer-kanon.md` byte-identisch, mit Kommentar „Quelle: docs/nav-footer-kanon.md — UNVERÄNDERT übernehmen!". Megamenü-Produktkarten bekommen Streichpreis + Sale-Preis + `−{{RABATT_PROZENT}}%`-Badge; Footer endet mit `.foot-sale`-Zeile (Sale-Botschaft als letzter Eindruck jeder Seite).
3. **Sticky-Mobile-CTA** (fixed bottom, <640 px, via IntersectionObserver erst nachdem `#angebot` im Viewport war, danach `io.disconnect`; Fallback: sofort sichtbar; `body{padding-bottom:84px}` mobil). Botschaft: `−{{RABATT_PROZENT}}% auf alles / Code {{SALE_CODE}} · nur bis {{SALE_ENDE}}`.
4. **GWP-Gating-Script** (Abschnitt 5) + **Hub-Chip** + gesammelte **FLAG-Liste** am Dateiende.

### 2.1 Homepage

- Kampagnen-Hero **ersetzt** den Standard-Hero: Kicker-Pill (`{{AKZENT_EMOJI}} {{SALE_NAME}} · {{SALE_ZEITRAUM}} · Code {{SALE_CODE}}`), H1 = `{{KAMPAGNEN_CLAIM}}`, Social-Proof-Zeile, Lead mit Mechanik-Erklärung, CTA zur PLP, `cta-sub` mit ALLEN Konditionen + *-Fußnote mit Ausnahmen. Im Visual das **Kampagnen-Signet** `.badge-25`: rundes Badge in Sale-Farbe, −8° rotiert, gestrichelte weiße Innen-Border, `−{{RABATT_PROZENT}}%` + Subline.
- Alle Produktkacheln (Slider, Megamenü) mit `sale-badge--corner`; Mix&Match-Sektion + GWP-Tease (`gwp-gated` + `gwp-timebar`); Zickzack-Sektionen mit strikt alternierender Bildseite; Review-Wall (6 Karten, inkl. mind. 1 Sale-Einwand); Abschluss-CTA mit Sale-Recap.

### 2.2 PLP (Sale-Collection)

- Hero mit `hero-deadline`-Pill („Endet am {{SALE_ENDE}}, 23:59 Uhr").
- **Benefit-Band**: 5 starke Kurz-Benefits mit `*` + `benefit-claims`-Fußnote (wörtliche EU-Claims + Nährstoff→Produkt-Zuordnung).
- Tiles: `sale-badge--corner`, redaktionelle Badges (Bestseller/NEU) farblich getrennt, Ausnahme-Artikel mit abweichendem Badge (gestrichelte Sale-Border) statt Corner-Badge; `tile-price` als Dreiklang + Mikro-Label `with-code` („mit {{SALE_CODE}}" / bei Festpreis „Deal-Preis, kein Code nötig"); `abo-note` (Abos ausgenommen); 1 Testimonial; Finale-CTA auf `bg-summer-sale`.

### 2.3 PDP (Master + Klone)

- Kaufbox: Badge-Row, Toggle **Einmalkauf ({{SALE_CODE}}) / Spar-Abo (vom Sale ausgenommen)**, Preis-Dreiklang + Grundpreis-Zeile, `qty-grid` mit 3 Staffeln (größte mit `{{VORRAT_LABEL}}`-Tag + absolutem Erspar-Argument).
- **`promo-atc` direkt über dem ATC-Button**: Titel `−{{RABATT_PROZENT}}% mit Code {{SALE_CODE}} — nur bis {{SALE_ENDE}}` + Mini-Countdown (dieselbe Deadline, EIN gemeinsames `tick()`-Script für Bar + Mini) + klickbarer Code-Chip mit Copy-to-Clipboard („Kopiert ✓" 2 s, Fallback ohne Fehler) + Kleingedrucktes (Auto-Einlösung, MOV, kein Stacking). ATC-Button-Text enthält den Live-Preis und aktualisiert bei Mengenwechsel.
- `gwp-hint` mit **Live-Lücken-Rechner** („Noch X € bis zu deiner gratis {{GWP_NAME}}" → „🎉 Geschafft").
- Abo-Panel mit `abo-fair`-Block; Wirkstoff-Karten nach Zweischicht-Claims-System (Abschnitt 3); Saison-Kontext-Sektion mit `{{KERN_HOOK}}` (FLAG:STUDIE); Vergleichstabelle mit Sale-Preiszeile; 3 Testimonials; Cross-Sell mit Badges; FAQ mit Sale-Fragen; Flag-Sammelliste.
- Galerie: echte Packshots + `photo-tile`-Platzhalter mit vollständigem Bild-Prompt im `data-prompt`-Attribut (Abschnitt 7).

### 2.4 Cart

- `gwp-card` oben: 2 Meilenstein-Chips („Ab {{MOV_EUR}} € → {{RABATT_PROZENT}} % mit Code" / „Ab {{GWP_SCHWELLE_EUR}} € → GRATIS {{GWP_NAME}} (Wert {{GWP_WERT_EUR}})", Tick ○→✓), Fortschrittsbalken mit Dots (% bzw. 🎁 → ✓), `aria-live`-Message in 4 Zuständen (leer / unter MOV / unter GWP / erreicht — Restbetrag ROT).
- Beim erstmaligen GWP-Unlock: dezente **Konfetti-Animation** (≈26 Partikel in Kampagnenfarben, respektiert `prefers-reduced-motion`, KEIN alert) + `scrollIntoView`; GWP als eigene Gratis-Zeile („🎁 Geschenk", Streichwert → 0,00 €, „automatisch dazugelegt").
- Summary fix: Zwischensumme → Rabatt {{SALE_CODE}} (−X %) → GWP GRATIS → Versand → Gesamt → **Du-sparst-heute-Pill**. Code-Feld vorausgefüllt („Angewendet ✓"); fremde Codes zurücksetzen: „Kein Code-Stacking — {{SALE_CODE}} ist bereits dein bester Deal."
- Markt-Fußnote: GWP-Schwellen je Markt als Tabelle + vollständige Ausnahme-/Stacking-Regeln. Reco-Grid aus CATALOG (`reco:true`). Trust-Bullets (Garantie, GWP behalten [FLAG:LEGAL], Gratis Rücksendung).

### 2.5 Spar-Abo

- Sale-Ausschluss **offensiv umdeuten**: „Dein Abo ist der Dauer-Sale: bis zu {{RABATT_PROZENT}} % — das ganze Jahr" + „Der Code endet am {{SALE_ENDE}} — dein Abo endet nie."
- Pflicht: ehrliche Vergleichstabelle Einmalkauf-mit-Code vs. Quartals-Abo (Zeilen: Rabatt / Gilt bis / Beispielpreis / Sortiment / Versand / Extras mit `gwp-gated`/`gwp-alt` / „Nachdenken nötig?"); **Kombi-Move-Kasten** („{{RABATT_PROZENT}}+{{RABATT_PROZENT}}"-Badge: Abo fürs Kernprodukt + Code für alles Nicht-Abo-Fähige — „Zwei Rabatte, null Kompromiss"); Abschluss-CTA „Der Sale endet am {{SALE_ENDE}}. Dein Abo nicht."; abweichender Sticky-CTA mit Dauer-Sale-Botschaft.

### 2.6 LP1 (Longform, CRM) — die 14-Sektionen-Dramaturgie

Jede Sektion hat genau EINEN Zweck. **Nicht umsortieren** — einzige erlaubte Variante ist die **Hero-Prioritäts-Regel** (4.8): Gibt es ein `hero_feature`-Bundle UND ein Hero-Produkt, wird Sektion 5 zum BUNDLE-Bestseller-Block und das Hero-Produkt bekommt einen eigenen Feature-Block mit Paketwahl zwischen Sektion 6 und 7; nur Bundle-Hero → Sektion 5 = Bundle, Produkte bleiben im Zickzack (Sektion 7); nur Produkt-Hero → Original-Muster wie unten.

| # | Sektion | Zweck |
|---|---|---|
| 1 | Announcement-Bar | Code + Countdown |
| 2 | Header (Kanon) | Navigation |
| 3 | Hero mit `?vn=`-Personalisierung | Versprechen + erster CTA |
| 4 | Dunkle Problem-Sektion mit Video | Der EHRLICHE Grund für den Sale („Warum dieser Special Sale?") |
| 5 | Bestseller-Hero mit 3 Staffel-Karten | Lösung + AOV-Hebel |
| 6 | Regret-Testimonials (3) | Aufschub emotional teuer machen |
| 7 | 4 Zickzack-Produktblöcke mit Paketwahl | Mix&Match konkretisieren |
| 8 | Bundle-Sonderfall | Kuratierte Ausnahme ausloben |
| 9 | Einwand-Testimonials (3) | Einwände auflösen |
| 10 | Garantie-Sektion | Risk Reversal |
| 11 | 12-Fragen-FAQ | FAQ als Verkaufswerkzeug (inkl. `gwp-gated`-Items) |
| 12 | Großer 4-Einheiten-Countdown | Deadline + Nie-Reset-Versprechen („startet nicht heimlich neu") |
| 13 | Weggabelung (warten=Verlustliste / kaufen=Gewinnliste) + Recap-Box + finaler CTA + personalisierte P.S.-Zeile | Entscheidung |
| 14 | EFSA-Claims-Fußnote | Compliance |

**Pflicht-Conversion-Bausteine in der Dramaturgie (Regeln in Abschnitt 10):** Fast-Action-Badge im Hero direkt unter dem Countdown (10.3); VIP-Leiste via `?early=1` (10.6); zitierte Studienzahl + Quellen-Fußnote in der Problem-Sektion (10.7); **Wirk-Timeline zwischen Antwort-/Problem-Auflösung und Bestseller-Block** (10.4); **Value-Stack mit Gesamtwert-Anker direkt VOR den Staffel-Karten** — `id="angebot"` bleibt dabei auf der Bestseller-Sektion, damit Sticky-CTA-Observer und alle Deep-Links stabil bleiben (10.1); Garantie-Staffel-Zeile in jeder der 3 Karten (10.5); Reminder-Box nach der Regret-Sektion (10.8).

Dazu: eigener **Cart-Drawer** (Abschnitt 4), Gamification-Scroll-Balken (misst Fortschritt `#game-start` → dynamischer Endpunkt mit Fallback wenn GWP-Sektion entfernt; Meilenstein-Dots + Emoji-Konfetti; aus bei `prefers-reduced-motion`), Live-Social-Proof (Demo: deterministisch aus Tageszeit steigend + rotierender Ticker; live an echte Order-Events koppeln, als DEMO flaggen).

**Personalisierung:** JS liest `?vn=`, validiert per Regex-Whitelist `^[A-Za-zÄÖÜäöüß][A-Za-zÄÖÜäöüß-]{1,19}$`, kapitalisiert, schreibt NUR per `textContent` (XSS-sicher). Grammatik-Umschaltung H1 („Dein Sommer…" → „Rafael, dein Sommer…") + P.S.-Zeile. Ungültig/fehlend → stiller Fallback. CRM-Mails verlinken `lp1.html?vn={{Vorname}}`.

**Problem-Sektion (Detail):** dunkler Grund, H2 benennt den Feind, Kampagnen-Video im Postkarten-Rahmen (`autoplay muted loop playsinline`, `preload=metadata`, Poster, Pause bei `prefers-reduced-motion`, Caption mit „(Symbolbild)"), dann GENAU 3 Feinde-Karten (Emoji, H3, ein Claim-Satz — ungesicherte Claims mit FLAG:STUDIE), Brücken-Satz zum Angebot.

### 2.7 LP2 (Kurz-LP, Paid/Cold)

Reihenfolge: identische Announcement-Bar/Tokens/Nav → Hero mit **Offer-Fakten-Chips** (Code, %, MOV, Garantie) + Deadline-Pill → **Trust-Block früh** (Kundenzahl / Nr.-1-Claim / Garantie + Presse-Logos) → kompakte Warum-jetzt-Sektion ({{KERN_HOOK}}, Bild-Split) → Bestseller-Grid (6 Tiles mit Streichpreis + `−{{RABATT_PROZENT}}%`-Ecken-Badge) → GWP-Sektion (`gwp-gated` mit demo-note) → 3 Testimonials → Garantie-Box + 5-Fragen-Kurz-FAQ → dunkle Entscheidungs-Sektion (2 Optionen) als finaler CTA. Verlinkt auf PLP/PDPs, **kein eigener Drawer**; vereinfachtes GWP-Gating (ohne `gwp-alt`).

### 2.8 Hub (`<kampagnen-slug>.html`, z. B. `summer-glow-sale.html` — nie `index.html`, Root gehört dem Sale-Wizard)

Interne Übersicht: H1 mit Kampagnenname, Karten-Grid „Alle Assets der Kampagne" mit je Link + Ein-Satz-Zweck + Status. Der Hub ist Startpunkt jeder Review-Session.

---

## 3. Copy-Regeln (Rafaels 10 + extrahierte, dedupliziert)

### 3.1 Rafaels 10 stehende Regeln (immer, jede Kampagne)

1. **Zusatz-Nährstoffe IMMER ausloben:** Benefits groß mit Sternchen`*`, darunter klein die wörtlichen EFSA-Claims (Vitamin C → Kollagenbildung Haut/Knorpel, Zink → Haut/Haare/Nägel, Biotin → Haut/Haare, Calcium → Verdauungsenzyme).
2. **Produktnamen nie abkürzen** (Kollagen Plus Lemon, Kollagen Intensiv — nie „K+ Lemon", nie „Intensiv").
3. **„Pakete/Packungen" statt „Dosen"**; Karten-Label als Zeitraum (1/3/6 Monate); Preis **pro Packung** prominent, Gesamtpreis klein.
4. **Headlines immer Deutsch.**
5. **Staffelrabatte statt flacher Rabatte; Prozente groß & rot; NIE „bereits eingepreist" schreiben.** (Ausnahmen positiv formulieren: „Schon fertig gerechnet", „mehr Rabatt, als der Code geben würde" — die Formulierung „bereits eingepreist" ist tabu, auch wenn ältere Demo-Badges sie noch tragen.)
6. **Keine Ländernamen bei Launch-Auslobungen.**
7. **Kein EU-/Behörden-Sprech in Kunden-Copy**; stattdessen Erfahrungs-Logik („längst selbst gespürt / eine Freundin erzählt / zehntausende Bewertungen"). Behörden-Wortlaut nur in den kleinen *-Fußnoten.
8. **Zeitgesteuertes Goodie-UI immer mit internem 🔒-Balken markieren; Überraschungs-Goodies erscheinen vor dem Stichtag NIRGENDS** (auch nicht als Bild, Teaser oder Social-Post).
9. **Nur Packshots auf Produktkarten/Heroes**; Beutel-Fächer zeigen die Paket-Anzahl.
10. **Zahlen von Rafael übernehmen, aber FLAG-Kommentar zur Verifikation dranlassen.**

### 3.2 Nie entschärfen + Flag-System

- Die **stärkste Formulierung schreiben**, jedes Risiko NUR als HTML-Kommentar flaggen — Rafael entscheidet händisch. Feste Präfixe: `FLAG:STUDIE` (Claim braucht Beleg), `FLAG:ZAHL` (Zahl/Erstmaligkeit prüfen), `FLAG:LEGAL` (rechtlich freigeben), `FLAG:FAKTEN` (Produktdaten gegen Etikett/Live-PDP), `FLAG:ECHTE STIMMEN` / `[ECHTE, VERIFIZIERTE STIMME NÖTIG]` (Beispiel-Testimonials), `[ASSET FEHLT]`.
- Am Ende **jeder** Asset-Datei: Sammel-Kommentar „WAS DU NOCH BRAUCHST" mit allen Flags der Seite + „BELEGT"-Liste verifizierter Fakten mit Quelle+Datum.

### 3.3 Claims-System (Zweischicht-Prinzip)

- **Oben groß und stark mit `*`** („Strahlende Haut*", „Kräftiges Haar*", „Feste Nägel*", „Bewegliche Gelenke*", „Gute Verdauung*"), **unten klein** (~0.72–0.74 rem, muted) die wörtlichen Claims „gemäß EU-Verordnung (EG) Nr. 1924/2006" inkl. Nährstoff→Produkt-Zuordnung in Klammern. Die starke Formulierung wird NIE abgeschwächt — Tragfähigkeit kommt ausschließlich über die Fußnote.
- **EFSA-Bausteine wörtlich, nie paraphrasiert:** (1) „Vitamin C trägt zu einer normalen Kollagenbildung für eine normale Funktion der Haut bei" (Variante: „… für eine normale Knorpelfunktion bei"); (2) „Zink trägt zur Erhaltung normaler Haut, normaler Haare und normaler Nägel bei"; (3) „Biotin trägt zur Erhaltung normaler Haut und normaler Haare bei"; (4) „Calcium trägt zur normalen Funktion von Verdauungsenzymen bei". Fußnoten-Formel: „Zugelassene Health Claims gemäß EU-Verordnung (EG) Nr. 1924/2006: [Claims mit · getrennt] (enthalten in {{PRODUKT}})."
- **Claimloser Hauptwirkstoff** (z. B. Kollagen): Muster „Was drin ist — und was es offiziell darf": starker emotionaler Nutzen-Frame + für Wirkstoffe MIT Claim ein Kasten „Offiziell bestätigt (EU-Health-Claim)" mit wörtlichem Claim; für den claimlosen Hauptwirkstoff stattdessen ein **„Ehrlich gesagt"-Kasten**, der die Lücke offensiv zum Vertrauens-Argument macht und auf Social Proof verweist. Studien nur als „Studie zeigt …" nach Freigabe (FLAG:STUDIE).

### 3.4 Testimonial-Regel

- Headline = **wörtlicher Kunden-Einwand** in typografischen Anführungszeichen; Fließtext löst den Einwand konkret auf; Schlüssel-Aussagen `<strong>`; Absender „Vorname N., Alter" + „Verifizierte Kundin · **(Beispiel)**" — „(Beispiel)" bleibt zwingend, bis eine echte Stimme eingesetzt ist (FLAG).
- Wirk-Aussagen in Testimonials mit **nummerierten Sternchen** (*¹ *² *³) + `.review-claims`-Fußnote, die jede Nummer einem wörtlichen Claim + Nährstoff + Produkt zuordnet. Aussagen ohne Wirkbezug (reine Sale-Erfahrung) brauchen kein Sternchen.
- Verteilung: Homepage-Review-Wall 6 Karten (inkl. mind. 1 Sale-Einwand wie „25 % auf alles klingt zu schön, um wahr zu sein"), PLP 1, Cart 1 (bei den Items), PDP 3, LP1 3+3 (Regret + Einwand).

### 3.5 Ehrlichkeit & Ausnahmen (3-Ebenen-Regel)

- Der Sale braucht **EINEN ehrlichen saisonalen Kern-Hook** als Kaufgrund statt künstlicher Verknappung (kein erfundenes Lager-Drama; die Saison selbst ist der Grund). Der Hook steht **wortgleich** auf Homepage, PLP, PDP, LP1/LP2 und in Ads.
- Jede Ausnahme vom Code wird auf genau **3 Ebenen** kommuniziert: (1) kurz als *-Fußnote am Hero-CTA; (2) am Artikel selbst (Ausnahme-Badge / Kachel-Subline / Toggle-Note); (3) vollständig mit Begründung in Cart-Markt-Fußnote + FAQ („Gilt {{SALE_CODE}} wirklich auf alles?"). Ausnahmen immer **positiv begründen**, nie nur verbieten. Plus immer: „Kein Code-Stacking" + MOV.
- Countdown-Ehrlichkeit: fixe Deadline, Nie-Reset-Versprechen explizit im Copy („startet nicht heimlich neu", „keine Verlängerung") — und danach auch wirklich hart enden (keine Nachlauf-Ads).
- Verknappung nur ehrlich mit konkreter Stückzahl („real limitiert — gut {{GWP_STUECKZAHL}}, wenn sie weg sind, sind sie weg").

---

## 4. Offer- & Preis-Muster

### 4.0 Rabatt-Modus (`{{RABATT_MODUS}}` — nicht jeder Sale ist sitewide)

Der Modus aus `offer.modus` entscheidet, wie Announcement-Bar, Hero und Badges gebaut werden. Alles Übrige (Dramaturgie, GWP, Countdown-Ehrlichkeit) bleibt identisch.

| Modus | Mechanik | Announcement-Bar | Hero | Badges & Streichpreise |
|---|---|---|---|---|
| `sitewide` (Default, Summer Glow) | Alles −`{{RABATT_PROZENT}}` % mit Code; Staffeln optional oben drauf | Standard-Muster 2.0: „X % auf ALLES mit Code [Chip]" + Countdown | `.badge-25`-Signet „−X % auf alles"; `cta-sub` mit allen Konditionen | `sale-badge--corner` + Preis-Dreiklang auf **allen** Kacheln |
| `staffeln_only` | KEIN Rabatt auf Einzelprodukte — Ersparnis nur über Paketgrößen (Staffel-Festpreise) und/oder Bundles; 1er = Normalpreis; Code darf leer sein | **Ohne Code-Chip**, stattdessen „Paket-Wochen"-Framing: „{{AKZENT_EMOJI}} {{SALE_NAME}}: Bis −X % im Paket — endet in [Countdown]" | Signet „Bis −X % im Paket"; Bestseller-Hero-Karten OHNE „mit Code"-Zeile (Festpreis-Kommunikation: „Deal-Preis, kein Code nötig") | Streichpreise NUR auf Staffel-/Bundle-Karten; 1er-Kacheln ohne Sale-Badge, Preis = Normalpreis; Cart ohne Code-Feld |
| `selektiv` | Nur Produkte mit `im_sale: true` sind im Sale; `{{RABATT_PROZENT}}` = Standard, `rabatt_prozent_override` je Produkt geht vor | „X % auf ausgewählte Lieblinge mit Code [Chip]" — nie „auf ALLES" behaupten | Hero führt NUR Sale-Produkte; Fußnote nennt den Scope ehrlich | Sale-Badges/Streichpreise NUR auf Sale-Produkten; PLP trennt „Im Sale"-Sektion vom Rest; Nicht-Sale-PDPs ohne `promo-atc`/Promo-Block; Nicht-Sale-Preise bleiben unangetastet |

Ehrlichkeits-Regel dazu (3.5 gilt weiter): der kommunizierte Scope muss dem Modus exakt entsprechen — bei `selektiv` niemals „auf alles", bei `staffeln_only` niemals einen Code andeuten.

**Code optional in jedem Modus:** Fehlt `{{SALE_CODE}}` (leerer String), werden die Preise direkt gesenkt — sämtliche Code-Bausteine dieses Playbooks (Bar-Chip, `promo-atc`-Code-Chip, Cart-Code-Feld, `em-codebox`, UTM-Auto-Code, „mit Code"-Labels) entfallen; das Framing wechselt auf „Preise bereits gesenkt", und die Streichpreise (Preis-Dreiklang 4.3) tragen die komplette Ersparnis-Kommunikation.

### 4.8 Größen (`{{GROESSEN}}`) & Bundle-Heros (`{{BUNDLE_HERO_LISTE}}`)

**Größen-Regel:** Preis und Sale-Zugehörigkeit leben auf **Größen-Ebene** (`produkte[].groessen`, z. B. 450 g/225 g bei den Pulvern). (1) Sale-Badge, Streichpreis und Preis-Dreiklang erscheinen NUR an Größen mit `im_sale: true` — eine reguläre Größe zeigt wortwörtlich den Normalpreis ohne jedes Sale-Element. (2) Produktkarten (PLP, Megamenü, Slider, Cross-Sell) zeigen „**ab X €**" = kleinster SALE-Preis über alle rabattierten Größen; existiert nur eine (rabattierte) Größe, entfällt das „ab". (3) Die PDP bekommt eine Größenauswahl mit Grundpreis-Zeile je Größe (4.2). (4) Größen ohne Preis (`normalpreis_eur: 0`, nicht im Sale) werden nicht gebaut — Preis bei Rafael erfragen, falls die Größe auf die Seite soll.

**Bundle-Hero-Regel:** Bundles mit `hero_feature: true` bekommen Feature-Plätze (Homepage-Feature-Sektion, PLP-Featured-Kachel oben, Bundle-Bestseller-Block auf der LP, eigener Mail-Absatz, Ads-Carousel-Slot) — sie ersetzen NIE das eine Produkt-Hero (`hero_angebot`). **LP-Prioritäts-Regel (verbindlich, Variante zu 2.6):** Bundle-Hero + Produkt-Hero → das Bundle führt die LP an (Bestseller-Block direkt nach dem Hero), das Hero-Produkt folgt weiter unten als eigener Feature-Block MIT Paketwahl/Staffeln; nur Produkt-Hero → Produkt oben (Summer-Glow-Muster); nur Bundle-Hero → Bundle oben, Produkte im Zickzack.

### 4.1 Staffel-Logik

- **1er-Paket = Normalpreis**; Rabatt kommt via Code, kaufmännisch gerechnet: `einzelSale = Math.round(price * (1 − {{RABATT_PROZENT}}/100))` (bei 25 %: `×0.75`).
- **3er/6er = FESTPREISE** mit eingepreisten `−{{STAFFEL_3ER_PROZENT}}%`/`−{{STAFFEL_6ER_PROZENT}}%` (Demo −30/−35), Anker = n× Normalpreis. Im CATALOG als `fixed:true` + `anchor` + `units`. **Fixed-Pakete sind vom Code ausgenommen (kein Doppelrabatt!), zählen aber voll zu MOV und GWP-Schwelle.**
- **Kuratiertes Sale-Bundle** ebenso als Festpreis (`fixed:true`, `anchor` = Summe der Einzelpreise), aktiv als Ausnahme ausgelobt im vertraulichen Ton („Ein Hinweis unter Freundinnen: Im {{BUNDLE_NAME}} stecken die {{RABATT_PROZENT}} % bereits im Preis — deshalb ist es vom Code ausgenommen"), Badge „Schon fertig gerechnet".

### 4.2 Rundung, Format, Single Source

- Rechenbasis **immer Cent-Integer**, nie Float-Euro. Ausgabe deutsch: `(c/100).toFixed(2).replace('.',',') + ' €'`. Sale-Preis kaufmännisch auf den Cent (Belege: 39,99→29,99 · 34,99→26,24 · 49,99→37,49).
- **Preisliste zuerst als Tabelle fixieren** (`{{PREISLISTE}}`, in `docs/site-map.md`), dann in ALLE Flächen synchronisieren (Megamenü, Slider, PLP, PDP-Kaufbox, Vergleichstabelle, Cross-Sell, Cart-Recos) — Preispaare byte-identisch, nie pro Seite erfinden.
- Legal-Zeile an jeder Kachel/Kaufbox: **Grundpreis-Zeile `{{GRUNDPREIS}}`** = Sale-Preis ÷ `{{FUELLMENGE}}` in kg, kaufmännisch auf den Cent (Demo: 29,99 € bei 450 g → „66,64 € / kg") + „inkl. {{MWST_SATZ}} MwSt., zzgl. Versandkosten"; Ausnahme-Artikel zusätzlich „· vom Code ausgenommen". Ohne Gramm-Füllmenge (Stück-Produkte) entfällt die Grundpreis-Zeile; fehlende Füllmenge → `FLAG:FAKTEN` gegen Live-PDP.

### 4.3 Anzeige-Konvention (Preis-Dreiklang)

Überall gleich: (1) `.price-old` Streichpreis durchgestrichen/muted/kleiner; (2) `.price-sale` Sale-Preis, Headline-Font, fett, Sale-Farbe, deutlich größer; (3) `.price-save` „Du sparst …" als Pill (Tint-Grund). Dazu: Ersparnis-**Prozent GROSS und ROT**, Ersparnis-**Euro GRÜN**; Preis **pro Packung** prominent + Gesamt-Zeile klein mit Streich-Anker; Zeitraum-Labels statt Stückzahlen („1 Monat / 3 Monate / 6 Monate" + „n Packungen"); nur beim 1er „mit Code {{SALE_CODE}}" unterm Prozent; Varianten-Produkte (`{{VARIANTEN_LISTE}}`) mit „ab"-Präfix als `<small>`.

### 4.4 Bestseller-Hero (Vorrats-Rechner)

`id="angebot"`: 3 Karten (1/3/6 Monate) für EIN Held-Produkt; der **6er ist der dramaturgische Held** (`feat`-Karte mit Orange-Border, Schatten, Top-Badge „{{AKZENT_EMOJI}} {{SAISON}}-Vorrat", mobil per `order:-1` nach oben). Jede Karte: Beutel-Fächer, Zeitraum, Preis/Packung, Gesamt+Streichpreis, Du-sparst-€, proportionaler Ersparnis-Balken, −%, ≈€/Tag, **Garantie-Staffel-Zeile** (`{{GARANTIE_STAFFEL}}`, 10.5), ATC-Button. Darunter Claims-Pill + €/Tag-Anker („ab {{PREIS_PRO_TAG}} am Tag — weniger als dein Espresso"). Direkt VOR den Karten steht der **Value-Stack mit Gesamtwert-Anker** (10.1); `id="angebot"` bleibt trotzdem auf dieser Sektion.

### 4.5 Beutel-Fächer

`.pouch-fan` = 6 Kopien EINES Packshots (erste mit alt-Text, Rest `aria-hidden`), `data-count="1|3|6"` steuert per CSS Sichtbarkeit/Höhe/Fächer-Transforms (±4–6°, translateX-Staffelung). **Kein eigenes Bild pro Bundle nötig.** Transition aus bei `prefers-reduced-motion`.

### 4.6 Zickzack-Produktblöcke (LP1)

Genau 4 Blöcke, Bildseite STRIKT alternierend (`.zz` Bild links / `.zz--rev` Bild rechts; mobil Bild zuerst). Je Block: H3 mit Rollen-Framing (Fundament / Rundum-Paket / Neuheit / Reise), 1 Absatz Copy, `pk-select`-Radiogruppe (Radio-value = CATALOG-Id `base/base3/base6`), großer Einzelpreis-Block, EIN ATC-Button, „Zum Produkt →" als Sekundär-CTA. Radio-Wechsel aktualisiert per JS: `data-add` des Buttons, Preis/Packung, Gesamt+Streichpreis, Ersparnis-Pill UND `data-count` des Fächers.

### 4.7 CATALOG & Cart-Drawer (LP1) / Cart-Logik (cart.html)

- **CATALOG**: zentrales JS-Objekt `id → {name, price (Cent), img, optional anchor/units/fixed:true}`; Staffel-Ids `baseId+'3'/'6'`. Auch Produkte OHNE eigenen LP-Button aufnehmen (Cart-Recos!), sonst gehen Positionen beim tab-übergreifenden Sync verloren.
- **Totals verbindlich:** (1) MOV (`{{MOV_CENT}}`) gilt auf Bestellwert **VOR** Rabatt; Code aktiv wenn `reg >= MOV`. (2) Rabatt NUR auf die nicht-fixed Zwischensumme: `discount = discReg − Math.round(discReg × (1−Rabatt))`. (3) `after = reg − discount`; GWP-Anspruch NUR wenn Code aktiv UND `after >= {{GWP_SCHWELLE_CENT}}` (**NACH** Rabatt). (4) „Du sparst heute" = Code-Rabatt + eingepreiste Ersparnis (`anchor − price` je fixed-Position) + GWP-Wert (nur wenn Geschenk drin).
- **Drawer-UI:** Slide-in rechts (`role=dialog`, `aria-modal`, Fokus auf Close, ESC/Backdrop/„Weiter stöbern" schließt, `body.drawer-open` sperrt Scroll). Progress-Leiste mit 2 Meilensteinen: MOV-Punkt bei `MOV/GWP-Schwelle` in % , GWP-Punkt am Ende; Dots %→✓ bzw. 🎁→✓. 4 Status-Botschaften mit ROTEM Restbetrag. Geschenk-Zeile automatisch (`dw-item--gift`, „🎁 Geschenk", Streichwert + GRATIS grün, Pop-Animation). Fixed-Positionen mit Tag „Bereits reduziert · vom Code ausgenommen". Checkout disabled bei leerem Cart. Cart-Count synchron an 3 Stellen (Drawer-Kopf, Cart-FAB, Topbar).
- **Persistenz:** localStorage-Key `{{CART_STORAGE_KEY}}` (Kampagnen-Präfix!) als `[{id,qty}]`, qty 1–99 geklemmt, unbekannte Ids beim Laden verwerfen. Tab-Sync via `storage`-Event; `window.resize` als Re-Render-Hook (das GWP-Gating dispatcht nach jedem Sichtbarkeits-Wechsel `resize`, damit Drawer + Gamification-Balken neu rechnen).
- **Lokalisierung:** GWP-Schwelle pro Land variabel (`{{GWP_SCHWELLEN_JE_MARKT}}`); Deadline immer ISO mit lokalem Offset.

---

## 5. Zeitgesteuerte Finale-Mechanik (Goodies & Finale-Specials — das komplette Muster)

Das Muster dieses Abschnitts ist **generisch**: Es steuert nicht nur Goodies, sondern JEDE Änderung, die erst im Finale sichtbar werden darf (`offer.finale`, Abschnitt 5.6). Referenz-Beispiel bleibt die Beauty Bag.

### 5.0 Goodies mit Zeitfenster (`{{GOODIE_LISTE}}`)

`goodies.liste` kann **mehrere** Goodies enthalten — jedes ist ein eigenes „Geschenk ab Bestellwert"-Muster mit eigenem Zeitfenster:

- **`zeitfenster: "sale"`** → offener Kaufanreiz **ab Tag 1**: GWP-Tracker im Cart/Drawer ab Launch, Kommunikation überall offen (Homepage, PLP, PDP-Lücken-Rechner, Mails ab Mail 2) — **KEIN Gating, kein Reveal, keine `gwp-timebar`**. Framing-Formel 5.1 gilt trotzdem (Geschenk mit Wert, nie Rabatt).
- **`zeitfenster: "finale"`** → das komplette zeitgesteuerte Muster 5.1–5.5 (Fenster = `{{GWP_START_ISO}}`–Deadline). **Nur `finale`-Goodies mit `ueberraschung: true` werden gated** (Reveal-Disziplin 5.4); `finale` ohne Überraschung darf ab Tag 1 als „ab {{GWP_START}}" angekündigt werden, ist aber erst im Finale einlösbar.
- **Mehrere Goodies** → EIN Cart-/Drawer-Tracker mit mehreren Meilensteinen nach aufsteigender Schwelle (Muster: die Summer-Glow-Gamebar mit 30 €-MOV-Punkt und 79 €-GWP-Punkt — je Goodie ein zusätzlicher Meilenstein-Dot mit 🎁→✓), „Du sparst heute" summiert alle erreichten Goodie-Werte.

### 5.1 Framing

GWP immer als **GESCHENK mit ausgewiesenem Wert**, nie als Rabatt. Pflicht-Formel in JEDEM Vorkommen: (1) „gratis {{GWP_NAME}} (Wert {{GWP_WERT_EUR}})", (2) Schwelle „{{GWP_SCHWELLE_EUR}} € Bestellwert" mit Klarstellung „nach Rabatt", (3) „automatisch in den Warenkorb gelegt — kein zweiter Code, kein Extra-Schritt", (4) „zusätzlich zu deinen {{RABATT_PROZENT}} %", (5) ehrliche Stückzahl-Verknappung, (6) Geschenk-Slogan `{{GWP_SLOGAN}}`. Das GWP gilt nur in den **letzten {{GWP_TAGE}} Tagen** und erzeugt den zweiten Kaufimpuls + Doppel-Verknappung (Zeit + Bestand) im Finale.

Ab dem Reveal wird der Inhalt konkret benannt: `{{GWP_INHALT}}` (aus `goodies.liste[].inhalt`) steht wörtlich in Mail 6, auf der Cart-Goodie-Karte und im Care-Makro („was ist drin + Wert") — Inhalts-Angaben mit `FLAG:FAKTEN` absichern, nie stillschweigend ändern. Für den CH-Markt gilt die Schwelle in CHF über `{{CHF_SCHWELLE}}` (aus `goodies.liste[].schwellen_chf`); fehlt der Wert, werden CHF-Preise **1:1 aus EUR** übernommen.

### 5.2 Markup-Konvention

- **JEDE** GWP-Erwähnung — Sektionen, FAQ-Items, Halbsätze in Testimonials/Recap/Fork, Drawer-Meilenstein 2, Geschenk-Zeile — trägt `class="gwp-gated"`.
- Wo der Satz ohne GWP anders lauten muss: Parallel-Element `class="gwp-alt"` mit Phase-1-Text (z. B. „Drei Dinge enden gleichzeitig…" vs. „Zwei Dinge enden gleichzeitig…"; Drawer-Botschaften doppelt als `#dwMsgGwp`/`#dwMsgAlt`).
- CSS: `.gwp-alt{display:none}`, sichtbar via `.gwp-alt-show`; `.gwp-phase1-hidden{display:none!important}` für die Demo-Vorschau.
- Vor jedem gated Block ein interner Balken `.gwp-timebar`: „🔒 Interne Notiz: zeitgesteuert — live erst im Finale ({{GWP_START}}–{{SALE_ENDE}})" (Rafaels Regel 8).

### 5.3 Script-Verhalten (auf jeder Seite)

- Flag `GWP_DEMO` (Demo `true`, live `false`).
- **Demo-Modus:** alles sichtbar + gestreifte `demo-note` („🔒 Interne Notiz — zeitgesteuerte Inhalte") mit **Vorschau-Button**, der `.gwp-phase1-hidden`/`.gwp-alt-show` + `body.gwp-preview-phase1` toggelt (Button-Text „Vorschau"/„Wiederherstellen").
- **Live-Modus:** `demo-note` entfernen; wenn NICHT im Finale-Fenster (`imFinale()`: now zwischen `{{GWP_START_ISO}}` und `{{SALE_DEADLINE_ISO}}`) → alle `.gwp-gated` per `el.remove()` **LÖSCHEN** (nicht verstecken — kein DOM-Rest, keine Leaks!), alle `.gwp-alt` einblenden, `resize` dispatchen. Im Finale-Fenster: alles sichtbar. Alle `.gwp-timebar` werden live IMMER entfernt.
- **KRITISCH (lp1.html-Muster):** `GWP_DEMO` existiert ZWEIMAL — im Zeitsteuerungs-Script UND im Cart-Script. Live **BEIDE** auf `false`.
- Der Drawer erkennt die aktive Phase selbst via `istGwpSichtbar()` (Gift-Row im DOM && nicht `.gwp-phase1-hidden`) und schaltet die Progress-Skala um: GWP sichtbar → Skala bis GWP-Schwelle (nach Rabatt); Phase 1 → Skala bis MOV (vor Rabatt), Meilenstein 1 rückt ans Ende.

### 5.4 Reveal-Disziplin (kanalübergreifend)

Vor `{{GWP_REVEAL_TAG}}` existiert das Goodie **NIRGENDS** öffentlich: keine Mail, kein Teaser, kein Social-Post, kein Ad, kein Bild. Mails 1–5 erwähnen es mit Absicht nicht; alle GWP-Stellen in Mails 6–8 tragen `gwp-gated` + internen Chip „🔒 GWP · ab {{GWP_REVEAL_TAG}} — vorher geheim". Ads mit GWP-Messaging dürfen vor dem Finale-Start NIE ausgespielt werden (Angle C erst ab `{{GWP_START}}`, 00:01 Uhr).

### 5.5 Live-Gang-Checkliste (vor Launch abarbeiten)

1. [ ] ALLE `GWP_DEMO`-Flags auf `false` (lp1 hat ZWEI, jede Seite mindestens eins — per grep prüfen: `grep -rn "GWP_DEMO" *.html`).
2. [ ] `{{GWP_START_ISO}}` + `{{SALE_DEADLINE_ISO}}` in ALLEN Scripts identisch (LPs, Shop-Seiten, emails.html).
3. [ ] Simulation Phase 1 (Systemzeit vor GWP-Start): keine `.gwp-gated`-Reste im DOM, `.gwp-alt`-Texte sichtbar, Drawer-Skala endet bei MOV.
4. [ ] Simulation Finale: GWP-Sektionen da, Drawer-Skala bis GWP-Schwelle, Geschenk-Zeile erscheint ab Schwelle.
5. [ ] Keine `.gwp-timebar` / `demo-note` mehr sichtbar.
6. [ ] Kein Goodie-Leak in Mails 1–5, Social-Posts vor Reveal, Ads-Angles A/B, OG-Images, Bild-Assets.
7. [ ] Live-Social-Proof von Demo-Simulation auf echte Order-Events umgestellt (oder Sektion entfernt).

### 5.6 Finale-Specials jenseits des GWP (`offer.finale`)

Gleiche Disziplin, drei Ausprägungen — alle mit `gwp-gated`-Muster (5.2/5.3), internen 🔒-Balken und Reveal-Disziplin (5.4):

- **`{{FINALE_SPECIALS}}`** (Specials kommen dazu, z. B. „Rabatt steigt auf 30 %", „Exklusives Finale-Bundle", „Gratis-Versand ohne MOV"): je Special ein zeitgesteuerter Block auf LP1/Homepage/Cart + Baustein in der Reveal-Mail; die Announcement-Bar wechselt im Finale auf die Special-Botschaft. Vor `{{GWP_START}}` NIRGENDS sichtbar.
- **`{{FINALE_ENTFALLEN}}`** (Angebote fallen weg, z. B. „Staffel-Pakete enden"): **umgekehrtes Gating** — das Element wird im Finale per `imFinale()` → `el.remove()` entfernt; VORHER trägt es ehrliche Verknappungs-Copy am Element selbst („nur bis {{GWP_START}}") und wird in Halbzeit-/Last-Call-Mail angekündigt. Hart enden, keine Ausnahmen.
- **`{{FINALE_RABATT}}`** (Rabatt ändert sich): zweite, zeitgesteuerte Preistabelle in `docs/site-map.md` (Rechnung nach Abschnitt 4, mit dem neuen Prozent); im Finale schalten Announcement-Bar, Badges, `promo-atc`, Mails und Ads GESCHLOSSEN um (grep-Check auf den alten Prozentwert!) + `FLAG:LEGAL`/`FLAG:ZAHL` für die Doppel-Kommunikation zweier Rabatt-Wahrheiten in einem Sale.

Fehlt `offer.finale` in der Spec komplett → keine Finale-Specials; das GWP aus `goodies` läuft unabhängig davon (Schritt-4-Logik „nur im Finale"). Die Live-Gang-Checkliste 5.5 gilt für Finale-Specials sinngemäß mit (Simulation Phase 1 + Finale für JEDEN gegateten Block).

### 5.7 Verlängerung (`sale.verlaengerung` — der klassische Move, zeitgesteuert vorbereitet)

Der Sale „endet" zur kommunizierten Deadline — und wird dann offiziell verlängert. Alles dafür wird **beim Bau fertig angelegt** (gleiches Gating-Muster wie 5.2/5.3, interne 🔒-Balken) und geht erst NACH der alten Deadline live:

1. **Bar-Wechsel:** Announcement-Bar schaltet zur alten Deadline auf „{{AKZENT_EMOJI}} VERLÄNGERT bis {{VERLAENGERUNG_ENDE}}" um; der Countdown zählt ab dann auf die ZWEITE Deadline-ISO (`verlaengerung.ende` + `T23:59:59` + Offset — beide ISO-Strings in `docs/site-map.md`, Umschalt-Logik im selben `tick()`-Script).
2. **Countdown-Disziplin:** Die Nie-Reset-Regel (2.0/3.5) bleibt heilig — der Verlängerungs-Wechsel ist der EINZIGE erlaubte Deadline-Wechsel, wird als offizielles „Verlängert!"-Announcement inszeniert (nie stillschweigend) und die zweite Deadline endet dann wirklich hart. „Keine Verlängerung"-Formulierungen der Hauptphase → `FLAG:LEGAL`, Rafael entscheidet das Wording.
3. **+3 Mails fix** (Muster 8.1): „Verlängert!"-Announcement am Morgen des ersten Verlängerungs-Tags, Last Call mittags + Final Hours abends am letzten Verlängerungs-Tag.
4. Kein `sale.verlaengerung`-Key in der Spec → keine Verlängerungs-Bausteine bauen.

---

## 6. Design-Theming

### 6.1 Pro Sale austauschbar

| Element | Variable | Demo |
|---|---|---|
| Sale-Akzentfarbe (`--sale`) | `{{SALE_FARBE}}` | `#b00023` |
| Tint (`--sale-tint`) | `{{SALE_TINT_FARBE}}` | `#fbe7e7` |
| Kampagnen-Emoji | `{{AKZENT_EMOJI}}` | ☀️ |
| 3 Stimmungs-Verläufe (`bg-summer-hero` radial / `-sunset` / `-sale`) | `{{KAMPAGNEN_GRADIENT_FARBEN}}` | gold-light→cream u. a. |
| Motiv-System (Bild-Rahmen, Deko) | `{{KAMPAGNEN_MOTIV}}` | Postkarten (`postcard pc-l/pc-r` mit Rotation + Caption), Briefmarken (`.stamp`), Koffer |
| Caption-Ton | `{{CAPTION_TONALITAET}}` | „Liebe Grüße aus deinem Sommer" |
| Kampagnen-Signet | Inhalt/Subline von `.badge-25` | „−25 % / auf alles" |
| Bildwelt/Prompts | Saison-Stimmung in allen `data-prompt`s | „warm cream and gold tones, nostalgic sunlit summer mood" |

Für Halloween z. B.: dunkle Akzent-/Tint-Töne, 🎃, Herbst-Verläufe, neues Motiv-System (z. B. Laternen/Vintage-Poster) — **die CSS-Klassennamen und Strukturen bleiben**, nur Farben/Inhalte tauschen.

### 6.2 Marken-invariant (NIE anfassen)

- **Fonts:** Headlines & UI immer **Jost** (Sans); **Serif (Playfair) NUR fürs Logo-Wortmark** via `--font-serif`. Keine Serif-Headlines, nirgends.
- **Sale-UI-Farbdisziplin:** ALLE Sale-Elemente (Badges, Sale-Preise, Countdown-Bar, Cart-Count, GWP-Rahmen, Nav-Sale-Link) referenzieren ausschließlich `--sale`/`--sale-tint` — Brand-Palette (Marken-/Cream-/Orange-Töne) bleibt unangetastet.
- **Abstände** nur über die `--sp`-Skala.
- **Nav/Footer-Kanon** (`docs/nav-footer-kanon.md`) byte-identisch: Topbar mit CSS-Megamenü (`:hover` + `:focus-within`, kein JS; mobil <900 px kein Panel, Link direkt zur PLP; `.nav-sec` verschwindet <860 px), Footer mit Newsletter-Block + 3 Linkspalten (nicht gebaute Ziele `href="#"` + `title="Außerhalb des Demo-Scopes"`) + `.foot-sale`-Zeile.
- **Alle `:root`-Tokens identisch auf jeder Kampagnen-Seite** (ein Block, kopiert).

---

## 7. Bild- & Video-Rezepte

1. **Bildgenerierung nur mit GPT Image 2** (`gpt_image_2` via Higgsfield) — nie Nano Banana. Packaging-/Produkt-Referenzen liegen in den Higgsfield-Elements.
2. **Packshot-Regel (Rafaels Regel 9):** Auf Produktkarten, Heroes und im Megamenü nur echte Packshots. Echte Assets kommen vom **Live-Shop-CDN** (Logo `glow25-logo-gold.svg`, Packshots, Presse-/Händler-Logos — Herkunft dokumentiert in `docs/site-map.md`); Lifestyle-/Saison-Motive existieren im Live-Shop meist nicht und **müssen generiert werden**.
3. **Foto-Platzhalter-Konvention:** Wo ein generiertes Bild fehlt, steht eine `photo-tile` mit `role="img"`, `aria-label` UND dem **kompletten Bild-Prompt im `data-prompt`-Attribut** — so kann jede spätere Session das Bild ohne Kontext nachgenerieren. Prompt-Formel: `Photorealistic [Typ], [Kampagnen-Farbstimmung], [Saison-Mood], premium beauty editorial photography: [Szene]` — Produkte darin immer „unbranded / label turned away" (kein Fake-Branding generieren).
4. **Kampagnen-Video (Problem-Sektion):** Rezept aus Summer Glow: **GPT-Image-2-Keyframe(s) als Start-/Endbild + Video-Modell** (Demo: Kling 3.0 Turbo via Higgsfield; alternativ Seedance mit Start+Endbild). Motiv = der Kern-Hook visualisiert (Demo: Sonnenlicht wandert übers Gesicht, feine Linien zeichnen sich ein). Einbau: `<video autoplay muted loop playsinline preload="metadata" poster="…">` im Motiv-Rahmen, Caption „(Symbolbild)", Pause bei `prefers-reduced-motion`, Poster-PNG als Fallback.
5. **Asset-Ablage:** alles nach `assets/` mit sprechenden deutschen Dateinamen (`uv-sonne.mp4`, `beauty-bag.png`); Herkunft (CDN vs. generiert) in `docs/site-map.md` nachführen; fehlende Assets als `[ASSET FEHLT]` flaggen.

---

## 8. E-Mail- & Channel-Dramaturgie

### 8.1 CRM: 8 Kern-Mails, ein Job pro Sale-Tag — plus Zusatz-Mails & Postfach-Mechaniken

Genau EINE Kern-Mail pro Sale-Tag plus Tease am Vortag; dazu die Pflicht-Zusatz-Mails unten. Jede Mail hat genau EINEN Job:

| # | Tag | Job | Zeit | Kern |
|---|---|---|---|---|
| 1 | T−1 | **Tease** | 18:00 | Neugier OHNE Code/Prozent/Produkt; nur Exklusivität + konkreter Termin („morgen früh um 8") |
| 2 | Tag 1 | **Launch** | 08:00 PÜNKTLICH (versprochener Moment = Glaubwürdigkeit) | komplettes Offer, Codebox, Bestseller; Resend an Nicht-Öffner 19:00 mit Betreff B |
| 3 | Tag 2 | **Story** | 11:30 (Lunch) | Sale-Begründung edukativ, Video-Anker, „ohne Verkaufsdruck" |
| 4 | Tag 3 (Sa) | **Einwände** | 10:00 | „Wo ist der Haken?"-FAQ + Garantie |
| 5 | Tag 4 (So) | **Halbzeit** | 09:00 | ruhige Rechen-Mail (€/Tag, Vorrats-Ersparnis) — stärkster AOV-Hebel |
| 6 | Tag 5 (Mo) | **GWP-Reveal** | 08:00 | DER Überraschungs-Moment; startet Finale-Countdown |
| 7 | Tag 6 | **Last Call** | 17:00 | Regret-Framing |
| 8 | Tag 7 | **Final Hours** | 18:30 | kürzeste Mail: eine Headline, EIN CTA in Ich-Form („Ja, ich will …"), keine neuen Argumente |

- **Pflicht-Metadaten pro Mail:** Segment, Versandzeit mit Begründung, A/B-Betreff Variante B; dazu Versandplan-Tabelle Tag/Mail/Segment/Ziel/**eine** KPI.
- **Segmente:** Tease+Launch+Story+Reveal = gesamte Liste (Reveal AUCH an Käuferinnen → Zweitkauf); Einwände = Nicht-Käuferinnen + Öffnerinnen ohne Klick; Halbzeit = Bestandskundinnen priorisiert, Käuferinnen NICHT unterdrücken; Last Call + Final = NUR Nicht-Käuferinnen (Final: Klickerinnen priorisiert).
- **KPI-Kette:** Öffnungsrate → CTR+Umsatz/1.000 → Video-Klickrate → CVR der Klickerinnen → AOV (Ziel `{{AOV_ZIEL}}`) → Öffnung+Anteil Warenkörbe ≥ GWP-Schwelle → CVR/Tagesumsatz → Umsatz der letzten 6 Stunden.
- **Betreff-Muster:** Tease = mysteriöse Veränderung; Launch = Offer mit Zahl+Emoji; Story = Problem-Headline; Einwände = der Einwand als Frage; Halbzeit = leiser Anlass („Eine kleine Sonntagsrechnung ☕"); Reveal = Geschenk-Tease OHNE Inhalt („Wir legen was drauf 🎁"); Last Call = Regret-Neugier; Final = Minimalismus („Letzte Stunden"). Preheader IMMER konkret oder mit Neugier-Lücke. B-Variante meist `{{Vorname}}`+Konkretisierung. Merge-Tag `{{Vorname}}` mit ESP-Fallback (`{{VORNAME_FALLBACK}}`); Deep-Links `lp1.html?vn={{Vorname}}`.
- **Module:** rote `em-bar` mit Code in JEDER Mail AB Launch (Tease hat KEINE — kein Code vor Launch!), Bar-Text wechselt im Finale zu „⏳ Nur noch 3 Tage/Endet morgen/Endet heute"; `em-codebox` (gestrichelt, Code groß + Konditionen klein); `em-prod`-Zeilen; `em-math`-Rechnung (−Rabatt rot, GRATIS grün, „Dein Gesamtvorteil"); `em-cd`-Countdown-Kacheln (im ESP als Live-Timer); `em-tcard` mit „(Beispiel)"; Foto-Platzhalter mit `data-prompt`.

**Pflicht-Zusatz-Mails & Postfach-Mechaniken (Regeln in Abschnitt 10):**

- **Mail 1b (VIP-Early-Access, 10.6):** am Tease-Abend an `{{VIP_SEGMENT}}` — Frühzugang via `lp1.html?vn={{Vorname}}&early=1`; Zugang statt Rabatt; VIPs aus Mail 1 unterdrücken, Launch-Mail trägt den Beat „ab jetzt für alle offen"; kein Goodie-Leak.
- **Plain-Text-Founder-Mail (10.9):** Tag N−1 morgens als ZWEITE Mail des Tages (teilt sich den Betreff-Zähler mit dem Last Call) — persönlich vom Absender Rafael, ohne Template/Logo/Button, EIN nackter Link auf `lp1.html#angebot`.
- **Post-Purchase-Trigger (10.2):** +30 Min nach Kauf an Käuferinnen (außerhalb der Zählung): Reaffirm → Future-Pacing → Stock-up-Link zum Sale-Preis (`FLAG:TECH` Post-Purchase-Link) → Savings-Math; vor dem Reveal bag-frei.
- **Betreff-Zähler** `(X/{{MAILS_N}})` auf allen Offer-Mails ab Launch, Zählbasis = Sale-TAG (auch A/B-Varianten; Tease/VIP/Trigger ohne Zähler); **sichtbare Anker-Deep-Link-Zeile** „Direkt zum Angebot: lp1.html#angebot" ab der Launch-Mail (10.9); Launch-Mail lobt den **Fast-Action-Bonus** aus, Story-Mail meldet den Reststand (10.3); **Reminder-Kaskade** `{{REMINDER_KASKADE}}` an das `sale_reminder`-Segment zusätzlich zur Hauptsequenz (10.8).

**Verlängerungs-Muster (+3 Mails, nur wenn `sale.verlaengerung` gesetzt — 5.7):** Der Plan oben bleibt unverändert; die Verlängerung hängt GENAU drei Mails an:

| # | Tag | Job | Zeit | Kern |
|---|---|---|---|---|
| +1 | 1. Verlängerungs-Tag | **„Verlängert!"-Announcement** | MORGENS 08:00 | Offizielle Verlängerung als Nachricht inszenieren (ehrlich: „ihr habt gefragt, wir verlängern bis {{VERLAENGERUNG_ENDE}}"), Codebox/Offer-Recap, an ALLE Nicht-Käuferinnen + Öffnerinnen |
| +2 | letzter Verlängerungs-Tag | **Last Call** | mittags (~12:00) | Regret-Framing wie Mail 7, neue Deadline benennen — NUR Nicht-Käuferinnen |
| +3 | letzter Verlängerungs-Tag | **Final Hours** | abends (~18:30) | kürzeste Mail wie Mail 8: eine Headline, EIN CTA — danach ist wirklich hart Schluss (keine zweite Verlängerung, Nie-Reset-Versprechen gilt für die neue Deadline) |

Alle drei tragen intern `gwp-gated`-artige 🔒-Chips („ab {{VERLAENGERUNG_ZEITRAUM}} — vorher geheim") und leaken die Verlängerung VOR dem echten Ende in keinem Kanal (5.7).

### 8.2 Organic Social: 7 Posts, ein roter Faden

Dramaturgie wie eine Reise, Ton „warm, premium, souverän — keine Caps-Lock-Panik": **Post 1+2 Pre-Tease** (Motiv-Visual, KEIN Produkt/Rabatt/Code; „Glocke aktivieren"-CTA, Story-Countdown-Sticker auf den Launch-Moment) → **Post 3 Launch** (Offer komplett) → **Post 4 Mid-Sale Mix&Match** → **Post 5 GWP-Start** (erst ab Reveal-Tag!) → **Post 6 Last-Call-Story-Serie** → **Post 7 Final Hours** („endet ehrlich um 23:59"). Pro Post fix: Format, Visual-Direction im Kampagnen-Motiv-Stil, fertige Caption (**Hook = erste Zeile**), Hashtag-Set, CTA (immer „Link in Bio → LP2", Code via UTM auto-applied), Story-Elemente. Frage-Sticker im Tease füttern das UGC-Finale.

### 8.3 Paid Ads: 3 Angles, 3 Jobs

- **Angle A (Offer-led):** verkauft das Offer („{{RABATT_PROZENT}} % auf ALLES — zum ersten Mal" — FLAG:ZAHL gegen Promo-Historie). Läuft ab Launch.
- **Angle B (Problem-Hook):** begründet den Kauf mit `{{KERN_HOOK}}` inkl. zitierter Studienzahl `{{STUDIEN_ZITAT}}` (10.7, FLAG:STUDIE). Varianten: direkt → PLP (cold → LP2) vs. **Listicle-Zwischenseite** `listicle.html` für warmen Traffic (10.10).
- **Angle C (GWP-Finale):** macht das Finale zum Event („Nur noch {{GWP_TAGE}} Tage: {{GWP_NAME}} geschenkt"). **Live erst ab {{GWP_START}}, 00:01 Uhr — vorher NIE ausspielen.**
- Dazu: Google-RSA-Set mit Countdown-Customizer; **UTM + Auto-Code-Mechanik** (Kundin muss nie einen Code eintippen); Zielseiten-Matrix (Cold → LP2 „Vertrauens-Transfer zuerst", Warm → PLP/PDP); **Audience-Ausschlüsse:** Käuferinnen der Hauptphase aus A/B raus, ab Finale gezielt mit C zurückholen; Influencer-Audiences von den {{RABATT_PROZENT}}%-Ads ausschließen („wer 30 % kennt, klickt keine 25 %"); Prospecting vs. Retargeting gegeneinander ausschließen. Testing-Matrix gegen MER-Targets (A vs. B → Sieger vs. C → Visual-Tests). Harter Stopp zur Deadline — keine Nachlauf-Ads.

### 8.4 Influencer-Mechanik

- Creator bekommen **persönliche Codes über Sale-Niveau** (`{{INFLUENCER_CODE_MUSTER}}`, `{{INFLUENCER_RABATT_PROZENT}}` % > `{{RABATT_PROZENT}}` %) — „dein Code ist die beste Rabattstufe der ganzen Kampagne", auto-applied via Link.
- Jeder Creator erhält eine **personalisierte Shop-Seite** (`influencer-plp.html`-Muster: „<Name>s Auswahl", Code-Box, Intro-Testimonial, Favoriten-Grid) + ein **Briefing** (`briefings.html`-Muster) mit: Kampagnen-Story, Timeline (Hauptphase vs. GWP-Finale — Reveal-Disziplin gilt auch für Creator!), Code-Setup, Do's & Don'ts, Mindest-Deliverables (1 Reel, min. 2 Stories, Story-Countdown am letzten Tag), Mess-Setup, **Markt-Kapitel pro Land** mit kulturellen Notes + Beispiel-Wording (Rafaels Regel 6 beachten: keine Ländernamen in Launch-Auslobungen der Kunden-Copy).

### 8.5 Care-Makros

`macros.html`-Muster: oben **Ton-Spickzettel** („So klingt glow25") + **Offer-Fakten-Kasten** („nie aus dem Kopf zitieren — hier nachschauen") + **Eskalations-Hinweise** (wann NICHT selbst entscheiden). Dann Makros in 4 Blöcken: (1) Code & Rabatt (Code funktioniert nicht / MOV nicht erreicht / Influencer-Code + Sale-Code kombinieren?), (2) GWP (fehlt im Warenkorb / ausverkauft / was ist drin+Wert), (3) Bestellung & Versand (gestern bestellt, heute Sale / Code vergessen / Rückgabe+Garantie / Lieferzeit), (4) Sortiment & Sale-Ende (warum kein Abo-Rabatt / warum Bundle ausgenommen / Verlängerung? → Nein, ehrlich bleiben).

---

## 9. QA-Checkliste vor Übergabe

**Technik**
- [ ] Jede HTML-Datei rendert fehlerfrei; Inline-Scripts syntaktisch prüfen (`node --check` auf extrahierte Scripts bzw. Seite im Browser ohne Console-Errors laden).
- [ ] Countdown: EINE fixe ISO-Deadline mit Offset, identisch in allen Dateien (`grep -h "T23:59" *.html | sort -u` → genau ein Wert); bleibt bei 0 stehen.
- [ ] **Gating-Simulation** (Abschnitt 5.5 komplett): Phase 1 und Finale je einmal durchspielen; alle `GWP_DEMO`-Flags gefunden und geprüft.
- [ ] **Preis-Simulation:** Warenkorb-Fälle rechnen — unter MOV / über MOV / fixed-only / Mix / über GWP-Schwelle; MOV vor Rabatt, GWP nach Rabatt, kein Doppelrabatt auf fixed, „Du sparst heute"-Summe korrekt.
- [ ] **Value-Stack-Summen stimmen (10.1):** Gesamtwert-Anker = Cent-genaue Summe aus Beispielpaket + allen Boni (Phase-1- UND Finale-Variante); Boni-Spiegel-Zeile in Drawer + Cart rechnet dynamisch (Basis-Bonus immer, Premium-Bonus ab `{{BONUS_GATE_MENGE}}`, GWP-Wert nur bei erreichter Schwelle UND aktiver Finale-Phase; Fast-Action-Bonus NICHT einrechnen); Boni-Werte byte-identisch auf LP/Mails/danke.html.
- [ ] Preispaare byte-identisch in Megamenü/Slider/PLP/PDP/Vergleichstabelle/Cross-Sell/Cart-Recos (Single Source).
- [ ] `?vn=`-Personalisierung: gültiger Name, ungültiger Name (Fallback still), XSS-Versuch (`textContent`-only).
- [ ] localStorage-Key mit Kampagnen-Präfix; Tab-Sync funktioniert; unbekannte Ids werden verworfen.
- [ ] `prefers-reduced-motion` respektiert (Video, Konfetti, Fächer, Gamebar).

**Copy & Compliance**
- [ ] Alle FLAGs NUR als HTML-Kommentare (nichts entschärft, nichts gelöscht); Sammel-Liste „WAS DU NOCH BRAUCHST" am Ende jeder Datei.
- [ ] Claim-Fußnoten vorhanden: Benefit-Band, Wirkstoff-Kästen, Review-Claims (*¹ *² *³), EFSA-Fußnote am Seitenende; Claims WÖRTLICH.
- [ ] Jedes Beispiel-Testimonial trägt „(Beispiel)".
- [ ] **Kein Serif** außer Logo-Wortmark (grep nach `font-serif`-Verwendung).
- [ ] **Keine Abkürzungen** von Produktnamen; **keine „Dosen"** (grep: `grep -rn "Dose" *.html`); Headlines deutsch.
- [ ] Formulierung „bereits eingepreist" nirgends in Kunden-Copy (Rafaels Regel 5).
- [ ] Kein EU-/Behörden-Sprech außerhalb der *-Fußnoten; keine Ländernamen in Launch-Auslobungen.
- [ ] Ausnahmen auf allen 3 Ebenen kommuniziert; „Kein Code-Stacking" + MOV überall im Kleingedruckten.
- [ ] Reveal-Disziplin: Goodie vor Stichtag in KEINEM Kanal (Mails 1–5, Social 1–4, Ads A/B, Bilder).
- [ ] **Goodie-Disziplin auch in den neuen Conversion-Bausteinen (Abschnitt 10):** danke.html, listicle.html, Reminder-/Alarm-Boxen, VIP-Mail 1b und Post-Purchase-Trigger nennen das Überraschungs-Goodie NIRGENDS ungegated — jede Nennung `gwp-gated` + `gwp-timebar`, Phase 1 nur neutrale `gwp-alt`-„Finale-Überraschungs"-Teaser (grep über ALLE Dateien, auch cart.html).
- [ ] **Betreff-Zähler lückenlos (10.9):** `(1/{{MAILS_N}})` … `({{MAILS_N}}/{{MAILS_N}})` über alle Offer-Mails inkl. A/B-Betreff-Varianten; Zählbasis = Sale-Tag (zwei Mails an einem Tag teilen sich die Zahl); Tease-, VIP- und Trigger-Mails ohne Zähler.

**Konsistenz**
- [ ] Announcement-Bar, Nav, Footer byte-identisch auf allen Seiten (Kanon-Kommentar vorhanden).
- [ ] `:root`-Token-Block identisch; alle Sale-UI über `--sale`/`--sale-tint`.
- [ ] Zickzack-Bildseiten strikt alternierend, gegenläufig zum Hero beginnend.
- [ ] Hub (`<kampagnen-slug>.html`) verlinkt jedes Asset; jede Seite trägt den Hub-Chip.
- [ ] Abschließend: dieses Playbook einmal gegen das gebaute Paket gegenlesen — jede Regel entweder erfüllt oder mit Begründung als Abweichung an Rafael gemeldet.

---

## 10. Conversion-Bausteine (Pflicht-Layer über Abschnitt 2/4/8)

Diese 10 Bausteine sind seit Summer Glow **fester Bestandteil jedes Sales** — Wizard und Builder denken sie automatisch mit; Auslassung nur auf explizite Anweisung von Rafael. Alle bestehenden Regeln (Gating 5, Flags 3.2, Claims 3.3) gelten in jedem Baustein weiter.

### 10.1 Value-Stack mit Gesamtwert-Anker

Direkt VOR den Staffel-Karten (`id="angebot"` bleibt auf der Bestseller-Sektion!): Boni-Karten aus `{{DIGITAL_BONI}}` + gegatetes GWP (mit `gwp-timebar`) + neutrale `gwp-alt`-Teaser-Karte („🎁 Finale-Überraschung"), darunter die Summenzeile am Beispielpaket: „Gesamtwert {{STACK_GESAMTWERT}} — **Du zahlst heute: X €**" (Phase-1- und Finale-Variante getrennt rechnen). **Digital-Boni-Regel:** Basis-Bonus für ALLE Bestellungen, Premium-Bonus erst ab `{{BONUS_GATE_MENGE}}` — das Bonus-Gate ist ein AOV-Hebel Richtung 3er. Spiegel-Zeile „inkl. Boni im Wert von X €" in Drawer UND Cart-Summary, Wert dynamisch (Basis immer + Premium ab Gate + GWP-Wert nur bei Schwelle UND Finale-Phase). Boni-Werte überall byte-identisch; nicht existierende Boni `FLAG:ASSET`.

### 10.2 Post-Purchase-Seite (`danke.html`)

Pflicht-Seite nach dem Kauf als 6-Schritt-TSL: (1) Reaffirm („Großartige Entscheidung{, Vorname}", `?vn=`-Muster) → (2) Future-Pacing (erste Woche/Routine) → (3) Konsistenz-Risiko („geht das Kollagen aus, reißt die Routine") → (4) **Stock-up-OTO** `#angebot`: `{{OTO_PRODUKT}}` zu `{{OTO_PREIS}}`, „nur auf dieser Seite, nur jetzt", 1-Klick ohne erneute Zahlung (`FLAG:TECH` Shopify Post-Purchase) → (5) Savings-Math-Tabelle → (6) Countdown-Close. **Benchmark: OTO1-Take-Rate 20–30 %** — darunter Offer/Preis prüfen. Dazu der Post-Purchase-Trigger (+30 Min, 8.1); GWP-Disziplin gilt (P.S.-Teaser `gwp-alt`/`gwp-gated`).

### 10.3 Fast-Action-Bonus (Tag 1)

Nur mit ECHTER Limitierung: „Nur für die ersten {{FAB_KONTINGENT}}: {{FAB_BONUS}} gratis (Wert {{FAB_WERT}})" — nie Fake-Knappheit (`FLAG:ZAHL` Kontingent). Platzierung: Hero-Badge direkt unter dem Countdown + eigene Value-Stack-Karte („Fast-Action-Bonus · solange Vorrat"). **Eigener Mail-Beat:** Launch-Mail lobt ihn aus, Tag-2-Mail meldet den Reststand („über die Hälfte vergeben" — `FLAG:ZAHL` live pflegen). In der Boni-Spiegel-Zeile NICHT einrechnen (Kontingent nicht simulierbar — als Code-Kommentar dokumentieren).

### 10.4 Wirk-Timeline vor der Paketwahl

4-Stufen-Timeline `{{WIRK_TIMELINE}}` zwischen Antwort-Sektion und Bestseller-Block — verschiebt die Kauffrage von „wie teuer?" zu „**wie lange?**" und begründet 3er/6er sachlich. Wirkstufen tragen den wörtlichen EFSA-Claim mit `*`-Fußnote (Claims-System 3.3, Fußnote auf die zentrale Claims-Fußnote verlinken). Layout: horizontal per Grid mit Verbindungslinie, mobil vertikal; Brücken-Satz führt in die Paketwahl. Derselbe Timeline-Beat gehört in die Halbzeit-Mail („Woche 4–8 sitzt die Routine* — dein Vorrat entscheidet") und ins Listicle (Grund 3).

### 10.5 Garantie-Staffelung nach Paketgröße

Die Geld-zurück-Garantie wächst mit dem Paket: `{{GARANTIE_STAFFEL}}` — jede Staffel-Karte trägt ihre eigene Garantie-Zeile, die Garantie-Sektion rahmt sie als „die mutigste Garantie, die wir je gegeben haben" + „…oder du bekommst jeden Cent zurück. Punkt." + Trial-Reframe („Sieh den 3er einfach als 90-Tage-Test"). **Risk-Reversal als AOV-Hebel:** das größte Paket trägt das geringste Risiko. Jede Staffel-Zeile `FLAG:LEGAL`; bei Freigabe ALLE pauschalen Garantie-Nennungen angleichen (grep auf den alten `{{GARANTIE_TAGE}}`-Wert, v. a. FAQ).

### 10.6 VIP-Early-Access

`{{VIP_SEGMENT}}` bekommt **Zugang, nie Extra-Rabatt** (Kern-Regel — Rabatt-Treppen zerstören die Preisintegrität). Mechanik: Mail 1b am Tease-Abend („Du zuerst: dein Frühzugang ist offen", Insider-Ton) mit Link `lp1.html?vn={{Vorname}}&early=1`; die LP blendet bei `?early=1` per JS eine VIP-Leiste ein („🔑 Dein VIP-Frühzugang ist aktiv — 24 h bevor es alle erfahren"), ohne Parameter unsichtbar, kein Gating-Konflikt. VIPs aus Mail 1 unterdrücken; Launch-Mail trägt den Beat „ab jetzt für alle offen". Reveal-Disziplin gilt auch in 1b.

### 10.7 Zitierte Studienzahl am Kern-Hook

Der tragende `{{KERN_HOOK}}` bekommt EINE zitierte Zahl nach der Formel **Behauptung → Beweis → Übersetzung**: `{{STUDIEN_ZITAT}}` mit hochgestellter ¹, nummerierte Quellen-Fußnote `{{STUDIEN_QUELLE}}` am Sektionsende, Link „Mehr dazu in unserer Wissenschaft →" (`FLAG:STUDIE` bis Freigabe). Die Formulierung ist **WORTGLEICH** an jeder Hook-Stelle (LP1-Problem-Sektion, Story-Mail, Listicle Grund 1, Ads-Angle B) — vor Übergabe ein grep auf die Zahl über alle Dateien.

### 10.8 Sale-Reminder-/GWP-Alarm-Funnel

**Die Liste ist das Asset:** Reminder-Boxen auf LP1 (nach der Regret-Sektion), Homepage („Sale-Alarm statt Newsletter") und PLP — Copy-Muster „⏰ Noch nicht sicher? Wir erinnern dich." + Finale-Überraschungs-Teaser + „Nur 2 Mails, beide wichtig."; E-Mail-Feld als Demo ohne Funktion + `.nl-demo`-Notiz (`FLAG:TECH` Klaviyo-Segment `sale_reminder`). Kaskade `{{REMINDER_KASKADE}}` im ESP bauen; das Box-Versprechen („nur 2 Mails") muss zur tatsächlich gebauten Kaskade passen. Das Überraschungs-Goodie wird in den Boxen **NIE genannt** — nur der neutrale Teaser.

### 10.9 Postfach-Mechaniken

(1) **Betreff-Zähler:** alle Offer-Mails tragen `(X/{{MAILS_N}})`, gezählt nach Sale-TAG (zwei Mails an einem Tag teilen sich die Zahl; Tease/VIP/Trigger ohne Zähler) — macht die Deadline im Postfach selbst sichtbar. (2) **Plain-Text-Founder-Mail an Tag N−1:** persönlich von Rafael, ohne Template/Logo/Button (`white-space:pre-wrap`), ehrlicher Freundinnen-Ton, EIN nackter Link. (3) **Anker-Deep-Links:** ab der Launch-Mail eine sichtbare Link-Zeile „Direkt zum Angebot: lp1.html#angebot" (auch in Last Call + Final Hours) — nie nur Buttons; der Anker muss stabil auf der Bestseller-Sektion liegen (10.1).

### 10.10 Listicle-Zwischenseite für warmen Traffic

`listicle.html` als Advertorial-Zwischenschritt (Ads-Angle B, warme Audiences): H1 nach dem Muster „5 Gründe, warum tausende Glowies genau JETZT … (und warum Grund 3 dich überraschen wird)", schmale Artikel-Spalte mit Redaktions-Byline. **Je Grund GENAU EIN Proof-Element** (Statbox mit Studienzahl 10.7 / Staffel-Rechenkasten / Wirk-Timeline 10.4 / Garantie+Testimonial 10.5 / gegatetes Finale mit `gwp-alt`-Teaser). **GENAU EIN CTA** → `lp1.html#angebot`, kein Sticky-CTA (Ein-CTA-Regel). Fußnoten: Studie + EFSA-Claims + Preis-Konditionen.

---

## 11. Kaufbox-Fidelity & Sale-Kit (Theme)

Neben dem Microsite-Paket (Abschnitt 1) trägt jeder Sale einen **Shop-Layer im echten Custom-Theme** auf colostrum. Verbindliche Bau-Spec (Anker, Snippet-Namen, exakte Arbeitsteilung): `glow25-custom-theme/docs/theme-fidelity-spec.md`. Dieser Abschnitt ist das Regelwerk dahinter.

**Grundregel (für JEDEN Sale):** Das Sale-Theme = **Evergreen-Theme + Overlay**. Die Basis (`theme/` im Theme-Repo) wird für einen Sale **NIE neu gebaut oder umgebaut** — der Sale ist eine rein additive Overlay-Schicht auf einer Temp-Kopie (`scripts/sale/overlay.mjs`), gespeist ausschließlich aus der Spec (`deriveSale(spec)`, nichts hart kodiert). Dadurch ist die Kaufbox eines Sales die Evergreen-Kaufbox plus Sale-Elemente — detailgetreu wie glow25.de, Sale für Sale automatisch.

**Sale-Kaufbox-Elemente, die das Overlay aus der Spec erzeugt** (Sale-Rot = `--sale`, Headlines Jost):
1. **Corner-Sale-Badge** am Produktbild (PDP), oben rechts über der Galerie: `{{AKZENT_EMOJI}} −{{RABATT_PROZENT}} % · {{SALE_CODE}}`.
2. **Streichpreis-Anzeige (display-only)** im Preis-Block: berechneter Sale-Preis neben dem Normalpreis + „Du sparst {{RABATT_PROZENT}} %". **KEIN `compare_at`** — der Rabatt ist ein Checkout-Code, die Produktdaten bleiben unangetastet; ehrlich geframt als „im Warenkorb mit Code {{SALE_CODE}}".
3. **PDP-Countdown** im Promo-Block über dem ATC-Button — dieselbe fixe ISO-Deadline wie die Announcement-Bar, EIN gemeinsames Countdown-Script (Nie-Reset-Regel 3.5).
4. **„Abo vom Sale ausgenommen"-Marker** am Abo-Accordion: „ℹ️ Vom {{SALE_NAME}} ausgenommen" (3-Ebenen-Ausnahme-Regel 3.5, Ebene 2 am Artikel selbst).
5. **„{{VORRAT_LABEL}}"-Staffel-Kacheln (1/2/3 Pakete, Demo „Sommer-Vorrat")** über dem Mengen-Stepper: je Kachel setzt die Menge und zeigt **Menge × Sale-Preis** (Streich = Menge × Normalpreis → Menge × Sale-Preis, „Du sparst …"); größte Kachel mit Vorrats-Tag. Reine Bevorratung zum Sale-Preis, **keine** echten Bundle-Rabatte (das wäre App/Functions).

**Was NICHT ins Sale-Overlay gehört (bleibt automatisch identisch):**
- **Warenkorb & Checkout = Store-Ebene**, kein Theme-Teil → in jedem Sale byte-identisch, nichts zu tun. Der Warenkorb ist der Evergreen-Warenkorb + GWP-Tracker aus dem Overlay.
- **Der Abo-Umschalter (Einmalkauf ↔ Spar-Abo)** gehört ins **Evergreen-Theme** (`theme/`, nicht ins Sale-Overlay) und ist über **Shopify Selling Plans** funktional — glow25.de hat ihn immer. Er ist selling-plan-ready: existieren Pläne, erscheint der Abo-Tab automatisch; ohne Pläne bleibt er ausgeblendet (Graceful Fallback, kein Bruch). Der zugehörige einmalige Store-Setup (Shopify-Subscriptions-App + Selling Plans) steht in `docs/sale-builder-anleitung.md` (3.6 „Spar-Abo einrichten").

Erzeugt wird das Sale-Theme pro Sale mit `scripts/sale/sale-build.mjs <spec>` (Teil des Hub-Pakets, Abschnitt 1 „Hub-Paket" + Builder-Anleitung 3.5).

---

*Stand: 3.7.2026 — extrahiert aus dem Summer-Glow-Sale-Paket (Demo-Werte: SUMMER25, 25 %, 16.–22.7.2026, MOV 60 €, Beauty Bag ab 79 € nach Rabatt, Finale 20.–22.7.); erweitert um Rabatt-Modi (4.0, Code optional), Größen- & Bundle-Hero-Regeln (4.8), Goodies mit Zeitfenster (5.0), Copy-Lead, generalisierte Finale-Mechanik (5.6), Verlängerung (5.7, +3-Mails-Muster 8.1), die Sale-Typ-Systematik (0.5: `sale.typ` themen/flash/produkt) und die 10 Conversion-Bausteine (Abschnitt 10: Value-Stack, Post-Purchase, Fast-Action-Bonus, Wirk-Timeline, Garantie-Staffel, VIP-Early-Access, Studienzahl, Reminder-Funnel, Postfach-Mechaniken, Listicle). Ergänzt (5.7.2026) um Abschnitt 11 (Kaufbox-Fidelity & Sale-Kit im Theme: Sale-Theme = Evergreen + Overlay, Basis nie neu gebaut; Sale-Kaufbox-Elemente aus der Spec; Evergreen-Abo-Umschalter über Selling Plans — Bau-Spec `glow25-custom-theme/docs/theme-fidelity-spec.md`).*
