# Site-Map: Valentinstags Glow Sale — Preisliste + Asset-Herkunft (Stand 12.08.2026)

> **Single Source of Truth für Preise.** Alle Flächen (Megamenü, Slider, PLP, PDP, Vergleichstabelle, Cross-Sell, Cart-Recos, CATALOG in `lp1.html`/`cart.html`) müssen diese Zahlen byte-identisch übernehmen — nie pro Seite neu rechnen (Playbook 4.2).
> Basis: `docs/sale-spec.json` · Rechenregeln: `docs/sale-builder-anleitung.md` §4 · Referenz-Katalog & Asset-Bibliothek: `~/Desktop/Frenk/summer-glow-sale/docs/site-map.md` §7–§9.

---

## 1. Deadlines & Zeitfenster (identisch in ALLEN Scripts)

| Variable | Wert | Verwendung |
|---|---|---|
| `SALE_DEADLINE_ISO` | `2027-02-15T23:59:59+01:00` | JEDER Countdown (Bar, `promo-atc`-Mini, LP1 4-Einheiten-Countdown, `em-cd`) |
| `GWP_START_ISO` | `2027-02-14T00:00:00+01:00` | `imFinale()`-Fenster im GWP-Gating-Script ALLER Seiten |
| `GWP_REVEAL` | Sa 14.2., 08:00 | Mail 5 (Reveal), Social Post 4, Ads Angle C |
| `SALE_START` / `SALE_ENDE` | 11.2. / 15.2.2027 | Hero-Kicker, PLP `hero-deadline`, Sticky-CTA, Announcement-Bar |
| `SALE_ZEITRAUM` | 11.–15. Februar | Anzeige |
| `FINALE_ZEITRAUM` | 14.–15. Februar (2 Tage) | Finale-Kommunikation |
| `CART_STORAGE_KEY` | `love_cart` | localStorage (Kampagnen-Präfix — NIE Summer-Glow-Key wiederverwenden) |

---

## 2. Preisliste (Rechenbasis: Cent-Integer · Anzeige: deutsch mit Komma)

Rechenregel Playbook 4.1: `einzelSale = Math.round(preisCent × 0.75)` (25 %), Staffeln als Festpreis: `fest = Math.round(menge × preisCent × (1 − staffel/100))`, `anchor = menge × preisCent`.

### 2.1 Kollagen Intensiv (**HERO-PRODUKT** — `hero_angebot: true`)

| Größe | Normalpreis | 1er (Code −25 %) | 3er Festpreis (−30 %) | 6er Festpreis (−35 %) | Grundpreis (Sale/kg) |
|---|---|---|---|---|---|
| **75 g (30×2,5 g)** · `im_sale: true` | 49,99 € | **37,49 €** | Anker 149,97 € → **104,98 €** (−44,99 €, ≈34,99 €/Packung) | Anker 299,94 € → **194,96 €** (−104,98 €, ≈32,49 €/Packung) | 37,49 € / 0,075 kg = **499,87 € / kg** |

- €/Tag-Anker (6er): 194,96 € / (6 × 30 Tage) = **≈ 1,08 €/Tag** — „ab 1,08 € am Tag — weniger als deine Cappuccino-Extra-Portion"
- Packshot: `assets/kollagen-intensiv-packshot.jpg`
- Zusatzstoffe: Vitamin C · Biotin · Hyaluron (fixe Rezeptur, KATALOG-Konstante)
- Grundpreis-Zeile: `499,87 € / kg` — **`FLAG:FAKTEN`** gegen Live-PDP prüfen

### 2.2 Kollagen Plus

| Größe | Normalpreis | 1er (Code −25 %) | 3er Festpreis (−30 %) | 6er Festpreis (−35 %) | Grundpreis (Sale/kg) |
|---|---|---|---|---|---|
| **450 g** · `im_sale: true` | 39,99 € | **29,99 €** | Anker 119,97 € → **83,98 €** (−35,99 €, ≈27,99 €/Packung) | Anker 239,94 € → **155,96 €** (−83,98 €, ≈25,99 €/Packung) | 29,99 € / 0,450 kg = **66,64 € / kg** |
| 225 g | 0 € · `im_sale: false` · **nicht bauen** | — | — | — | — (`FLAG:FAKTEN` — Preis bei Rafael erfragen, falls Größe auf die Seite soll) |

- Packshot: `assets/kollagen-plus-freigestellt.png`
- Zusatzstoffe: Vitamin C · Zink · Biotin

### 2.3 Kollagen Pulver — Das Original

| Größe | Normalpreis | 1er (Code −25 %) | 3er Festpreis (−30 %) | 6er Festpreis (−35 %) | Grundpreis (Sale/kg) |
|---|---|---|---|---|---|
| **450 g** · `im_sale: true` | 29,99 € | **22,49 €** | Anker 89,97 € → **62,98 €** (−26,99 €, ≈20,99 €/Packung) | Anker 179,94 € → **116,96 €** (−62,98 €, ≈19,49 €/Packung) | 22,49 € / 0,450 kg = **49,98 € / kg** |
| 225 g | 0 € · `im_sale: false` · **nicht bauen** | — | — | — | — |

- Packshot: `assets/kollagen-original-freigestellt.png`
- Zusatzstoffe: Vitamin C

### 2.4 Collagen Booster Augenpads

| Größe | Normalpreis | 1er (Code −25 %) | 3er Festpreis (−30 %) | 6er Festpreis (−35 %) | Grundpreis |
|---|---|---|---|---|---|
| Stück-Produkt (kein g) · `im_sale: true` | 34,99 € | **26,24 €** | Anker 104,97 € → **73,48 €** (−31,49 €, ≈24,49 €/Packung) | Anker 209,94 € → **136,46 €** (−73,48 €, ≈22,74 €/Packung) | — (kein €/kg, weil Stück-Format · `FLAG:FAKTEN`) |

- Packshot: `assets/collagen-augenpads.jpg`
- Grundpreis-Zeile entfällt (Playbook 4.2 Stück-Produkte)

---

## 3. Bundles (Festpreise · vom Code ausgenommen · zählen zu MOV & GWP)

Playbook 4.1: Bundles im CATALOG als `fixed:true` mit `price = salepreis_eur × 100`, `anchor = normalpreis_eur × 100`.

### 3.1 Geschenk-Set „Für sie" (Hero-Feature — `hero_feature: true`)

| Feld | Wert |
|---|---|
| Inhalt | 1× Kollagen Plus (450 g) + 1× Collagen Booster Augenpads |
| Normalpreis (Anker) | 74,98 € (39,99 + 34,99) |
| Salepreis | **56,24 €** |
| Ersparnis | **18,74 € (−25 %)** |
| CATALOG-Id | `bundleSie` |
| Badge | „Schon fertig gerechnet" — NIE „bereits eingepreist" (Rafael-Regel 5) |
| Position | LP-Bestseller-Block direkt nach Hero (Hero-Prioritäts-Regel Playbook 4.8) · Homepage-Feature-Sektion · PLP-Featured-Kachel oben · Ads-Carousel-Slot |

### 3.2 Geschenk-Set „Für dich" (`hero_feature: false`)

| Feld | Wert |
|---|---|
| Inhalt | 1× Kollagen Pulver — Das Original (450 g) + 1× Collagen Booster Augenpads |
| Normalpreis (Anker) | 64,98 € (29,99 + 34,99) |
| Salepreis | **48,74 €** |
| Ersparnis | **16,24 € (−25 %)** |
| CATALOG-Id | `bundleDich` |
| Badge | „Schon fertig gerechnet" |
| Position | PLP-Tile · Bundles-Seite · Homepage-Slider |

---

## 4. GWP: Valentins-Überraschung (Finale 14.–15.2., `zeitfenster: "finale"`, `ueberraschung: true`)

| Feld | Wert |
|---|---|
| Name | Valentins-Überraschung |
| Wert (€) | **`FLAG:ZAHL` — Rafael muss liefern** (Playbook 5.1: Formel „(Wert X €)" in JEDEM Vorkommen zwingend) |
| Schwelle DE | **69 € nach Rabatt** |
| Schwelle AT | 69 € (übernommen aus DE, keine eigene AT-Schwelle in Spec — `FLAG:LEGAL` gegen aktuellen AT-Shop prüfen) |
| Schwelle CH | 69 CHF (1:1 aus EUR — keine `schwellen_chf` in Spec, Playbook 5.1 „fehlt der Wert, werden CHF-Preise 1:1 aus EUR übernommen") |
| Stückzahl | **`FLAG:ZAHL` — Rafael, echte Limitierung; NIE erfinden** |
| Inhalt | **`FLAG:FAKTEN` — leer in Spec, Rafael muss für Reveal-Mail/Cart-Karte/Care-Makro liefern** |
| Reveal-Tag | Sa 14.2. um 08:00 (Mail 5) |
| Zeitfenster | `imFinale()`: `2027-02-14T00:00:00+01:00` ≤ now ≤ `2027-02-15T23:59:59+01:00` |

**Reveal-Disziplin (Playbook 5.4):** Vor 14.2., 08:00 existiert die Valentins-Überraschung NIRGENDS öffentlich: keine Mail 1–4, kein Social 1–3, kein Ad Angle A/B, kein Bild-Leak, kein Alt-Text, kein OG-Image.

---

## 5. Announcement-Bar (2 Varianten, wechselt automatisch im Finale)

**Hauptphase (11.–13.2.):**
`💝 Valentinstags Glow Sale: 25 % auf ALLES mit Code [LOVE25] — endet in [HH:MM:SS]`

**Finale (14.–15.2., ab 00:01 durch dasselbe `tick()`-Script umgeschaltet):**
`💝 Finale: 25 % + gratis Valentins-Überraschung ab 69 € — endet in [HH:MM:SS]`

---

## 6. Megamenü / Slider / PLP-Karten (Preispaare byte-identisch)

Reihenfolge im Megamenü (Playbook 3.5 Ehrlichkeit — bei `hero_feature`-Bundle steht das Bundle zuerst):

| # | Ziel | Anzeige-Preis | Streich | Sale-Badge |
|---|---|---|---|---|
| 1 | `bundles.html#fuer-sie` | **56,24 €** | 74,98 € | −25 % · Hero-Feature |
| 2 | `pdp-intensiv.html` | **37,49 €** | 49,99 € | −25 % |
| 3 | `pdp.html` (Plus) | **29,99 €** | 39,99 € | −25 % |
| 4 | `pdp-original.html` | **22,49 €** | 29,99 € | −25 % |
| 5 | `pdp-augenpads.html` | **26,24 €** | 34,99 € | −25 % |
| 6 | `bundles.html#fuer-dich` | **48,74 €** | 64,98 € | −25 % |

Fußnote je Kachel: „inkl. 7 % MwSt., zzgl. Versandkosten" (`FLAG:FAKTEN` MwSt.-Satz DE/AT/CH prüfen).

---

## 7. CATALOG-Definition (kopieren in `lp1.html` + `cart.html`)

```js
const CATALOG = {
  // Kollagen Intensiv (HERO)
  intensiv:      { name:"Kollagen Intensiv",     price:3749,  img:"assets/kollagen-intensiv-packshot.jpg" },
  intensiv3:     { name:"Kollagen Intensiv · 3er",price:10498, anchor:14997, units:3, fixed:true, img:"assets/kollagen-intensiv-packshot.jpg" },
  intensiv6:     { name:"Kollagen Intensiv · 6er",price:19496, anchor:29994, units:6, fixed:true, img:"assets/kollagen-intensiv-packshot.jpg" },

  // Kollagen Plus (MASTER)
  plus:          { name:"Kollagen Plus",         price:2999,  img:"assets/kollagen-plus-freigestellt.png" },
  plus3:         { name:"Kollagen Plus · 3er",   price:8398,  anchor:11997, units:3, fixed:true, img:"assets/kollagen-plus-freigestellt.png" },
  plus6:         { name:"Kollagen Plus · 6er",   price:15596, anchor:23994, units:6, fixed:true, img:"assets/kollagen-plus-freigestellt.png" },

  // Kollagen Original
  original:      { name:"Kollagen Pulver — Das Original", price:2249,  img:"assets/kollagen-original-freigestellt.png" },
  original3:     { name:"Kollagen Original · 3er",        price:6298,  anchor:8997,  units:3, fixed:true, img:"assets/kollagen-original-freigestellt.png" },
  original6:     { name:"Kollagen Original · 6er",        price:11696, anchor:17994, units:6, fixed:true, img:"assets/kollagen-original-freigestellt.png" },

  // Augenpads
  augenpads:     { name:"Collagen Booster Augenpads",     price:2624,  img:"assets/collagen-augenpads.jpg" },
  augenpads3:    { name:"Collagen Booster Augenpads · 3er", price:7348, anchor:10497, units:3, fixed:true, img:"assets/collagen-augenpads.jpg" },
  augenpads6:    { name:"Collagen Booster Augenpads · 6er", price:13646, anchor:20994, units:6, fixed:true, img:"assets/collagen-augenpads.jpg" },

  // Bundles (Festpreise, vom Code ausgenommen)
  bundleSie:     { name:'Geschenk-Set „Für sie"',  price:5624, anchor:7498, fixed:true, img:"assets/geschenk-set-fuer-sie.jpg" },
  bundleDich:    { name:'Geschenk-Set „Für dich"', price:4874, anchor:6498, fixed:true, img:"assets/geschenk-set-fuer-dich.jpg" }
};

const RABATT = 0.25;           // Code-Rabatt LOVE25
const MOV_CENT = 3000;         // 30 € vor Rabatt
const GWP_SCHWELLE_CENT = 6900;// 69 € nach Rabatt (DE)
const GWP_WERT_CENT = 0;       // FLAG:ZAHL — Rafael, Wert der Valentins-Überraschung
const GWP_DEMO = true;         // vor Go-Live BEIDE Vorkommen in lp1.html + cart.html auf false!
```

---

## 8. Asset-Bibliothek

Herkunft: **CDN** = Live-Shop-Assets von glow25.de (bereits vorhanden im Referenz-Paket); **generiert** = für die Valentinstags-Kampagne neu zu erzeugen (GPT Image 2 + Kling 3.0 Turbo).

### 8.1 Aus dem Live-Shop-CDN (übernommen)

| Datei | Inhalt | Verwendung |
|---|---|---|
| `glow25-logo-gold.svg` | Logo | Header aller Seiten |
| `kollagen-intensiv-packshot.jpg` | Kollagen Intensiv Packshot (HERO) | Hero, PDP-Master, Beutel-Fächer, Mail 2, Cross-Sell |
| `kollagen-plus-freigestellt.png` | Kollagen Plus freigestellt | PDP, PLP-Tile, Slider, Megamenü |
| `kollagen-original-freigestellt.png` | Kollagen Original freigestellt | PDP, PLP-Tile, Slider |
| `kollagen-plus.jpg` / `kollagen-pulver-original.jpg` | Alt-Packshots | Optional für Homepage-Slider |
| `collagen-augenpads.jpg` | Augenpads Packshot | PDP, Bundle-Fotos |
| `hero-kollagen-desktop.jpg` | Homepage-Hero-Original | Fallback / Kollagen-Motiv |

### 8.2 Für den Valentinstags-Sale zu generieren (`FLAG:ASSET`)

| Datei | Prompt-Kern | Verwendung |
|---|---|---|
| `assets/valentins-hero-desktop.jpg` | „Photorealistic beauty editorial, romantic candlelit love-letter mood, soft rosé & deep red palette (#b04658 accents), silk ribbon, rose petals scattered on cream linen, a handwritten letter with red wax seal, unbranded collagen product with label turned away, elegant 40-something woman's hand in soft focus, editorial premium photography, no text no logos" | Homepage-Hero, LP1-Hero |
| `assets/geschenk-set-fuer-sie.jpg` | Kollagen Plus + Augenpads auf Rosé-Soft-Untergrund, Seidenband-Bogen, Rosenblätter | Bundle-Hero, PLP-Featured, Mail 2 |
| `assets/geschenk-set-fuer-dich.jpg` | Kollagen Original + Augenpads, gleiche Ästhetik, warmer Ton | Bundle-Tile, Homepage-Slider |
| `assets/valentins-ueberraschung.png` | **PACKSHOT DER ÜBERRASCHUNG — vor Reveal INTERN**, `[ASSET FEHLT] FLAG:FAKTEN`. NICHT vor 14.2. auf Server pushen | Mail 5, Cart-Card, Care-Makro |
| `assets/zeit-kollagen-video.mp4` | Kern-Hook „Zeit ist der stille Feind": Zeitraffer einer aufgehenden/untergehenden Kerze, im Rand die Andeutung feiner Linien, warm-golden-rot. Poster: `assets/zeit-kollagen-poster.jpg` | LP1-Problem-Sektion, Story-Mail |
| `assets/valentins-briefumschlag.jpg` | Motiv-Element: Wachssiegel + Seidenband auf Creme | Announcement-Bar-Fallback, Social Post 1 (Tease) |

### 8.3 Video-Rezept (Playbook 7.4)

**Kampagnen-Video (Problem-Sektion, `zeit-kollagen-video.mp4`):**
- Start-Keyframe: GPT-Image-2-Rendering „Kerze frisch angezündet, Rosé-Kerzenlicht, Creme-Untergrund, Rosenblätter am Rand"
- End-Keyframe: „gleiche Szene · Kerze zur Hälfte niedergebrannt, sanfte Zeitraffer-Andeutung"
- Video-Modell: Kling 3.0 Turbo (via Higgsfield) — 6–8 Sek. Zeitraffer
- Einbau: `<video autoplay muted loop playsinline preload="metadata" poster="assets/zeit-kollagen-poster.jpg">` im Wachssiegel-Rahmen; Pause bei `prefers-reduced-motion`; Caption „(Symbolbild)"

---

## 9. Grundpreis-Formel (verbindlich, Playbook 4.2)

Sale-Preis (1er) ÷ Füllmenge in kg, kaufmännisch auf den Cent. Live auf jede Kachel/Kaufbox drucken.

| Produkt | 1er Sale | Füllmenge (kg) | Grundpreis |
|---|---|---|---|
| Kollagen Plus 450 g | 29,99 € | 0,450 | **66,64 € / kg** |
| Kollagen Original 450 g | 22,49 € | 0,450 | **49,98 € / kg** |
| Kollagen Intensiv 75 g | 37,49 € | 0,075 | **499,87 € / kg** (`FLAG:FAKTEN` Portions-Format vs. Live-PDP) |
| Augenpads | 26,24 € | — | Grundpreis-Zeile entfällt (Stück-Produkt) |
| Bundle „Für sie" | 56,24 € | — | Grundpreis-Zeile entfällt |
| Bundle „Für dich" | 48,74 € | — | Grundpreis-Zeile entfällt |

Legal-Zeile je Kachel/Kaufbox: `[Grundpreis] · inkl. 7 % MwSt., zzgl. Versandkosten` (`FLAG:FAKTEN` MwSt.). Ausnahme-Artikel (Bundles, Spar-Abo) zusätzlich: `· vom Code ausgenommen`.

---

*Erstellt aus `docs/sale-spec.json` · Preisrechnung Playbook 4.1/4.2 · Asset-Herkunft vs. Live-Shop-CDN dokumentiert.*
