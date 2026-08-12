# Sale-Builder-Anleitung — Von der sale-spec.json zum fertigen Kampagnen-Paket

> **Die Bedienungsanleitung zur Sale-Fabrik.** Sie beschreibt Schritt für Schritt, wie ein Claude-Agent aus einer Spec (erzeugt von `sale-wizard.html`) das komplette 360°-Paket baut.
> **Regelwerk dahinter:** `docs/sale-playbook.md` — jede inhaltliche Frage (Copy, Preise, GWP, Design, Kanäle) beantwortet DAS Playbook. Dieses Dokument regelt nur: Eingang → Validierung → Mapping → Bau-Reihenfolge → Übergabe.
> **Referenz-Implementierung:** dieses Repo (`~/Desktop/Frenk/summer-glow-sale/`) = Summer Glow Sale.

---

## 1. Eingang: Wie die Spec ankommt

Zwei gleichwertige Wege — beide erzeugen exakt dasselbe JSON-Schema (Quelle: `buildSpecFromData()` in `sale-wizard.html`):

1. **JSON-Datei:** Rafael legt `sale-spec.json` ins Repo (oder hängt sie an). → Datei einlesen, parsen, validieren.
2. **Eingefügter Bau-Auftrag:** Rafael klickt im Wizard „Bau-Auftrag kopieren" und fügt den Prompt ein. Der Prompt lautet: *„Baue aus dieser Sale-Spec das komplette Kampagnen-Paket nach docs/sale-playbook.md und docs/sale-builder-anleitung.md. Aktueller Sale bleibt unangetastet; neues Paket als eigene Seiten. Spec: { … }"* → Das eingebettete JSON ist die Spec, wortgleich behandeln wie Weg 1.

**Erster Schritt IMMER:** Spec als `docs/sale-spec.json` in den **neuen** Kampagnen-Ordner legen (Abschnitt 3, Welle 1) — sie ist die Single Source of Truth der Kampagne und Grundlage von `docs/campaign-brief.md`.

**Alt-Spec-Konvertierung (macht der Wizard beim Import automatisch — beim Bau ankommende Alt-Specs genauso behandeln):**
- `goodies.gwp` + `gwp_aktiv` (Alt-Schema) → `goodies.liste[0]`; `nur_im_finale: true` → `zeitfenster: "finale"`, sonst `"sale"`.
- Produkt-Einzel-Felder (`fuellmenge`/`normalpreis_eur`/`im_sale`/`preis_chf`) → `groessen[0]`; fehlende Katalog-Größen (z. B. die 225-g-Zeile der Pulver) werden mit Defaults ergänzt (ohne Preis, nicht im Sale).
- **Nur Sortiments-Produkte:** `produkte[]` darf ausschließlich Produkte der Wizard-`KATALOG`-Konstante enthalten (Erkennung über Namen ODER Packshot-Pfad). Fremdprodukte werden beim Import **übersprungen** — der Wizard meldet sichtbar „X Produkte übersprungen — nicht im Sortiment"; beim Bau: Rückfrage statt raten.
- Zusatzstoffe von Katalog-Produkten sind **fixe Rezepturen aus der KATALOG-Konstante** — abweichende Import-Werte überschreiben NICHT (die Konstante gewinnt immer).

### 1.1 Validierungs-Checkliste (VOR dem ersten Bau-Schritt abarbeiten)

**Pflichtfelder — fehlt eins → STOPP, Rückfrage an Rafael, nie raten:**
- [ ] `sale.name`, `sale.start`, `sale.ende` nicht leer.
- [ ] `sale.typ` ∈ {`themen`, `flash`, `produkt`} (Feld definiert der Wizard; fehlt der Key → als `themen` behandeln). **Bei `produkt`: genau EIN Eintrag in `produkte[]` UND dieser trägt `hero_angebot: true`** — sonst STOPP, Rückfrage (Playbook 0.5).
- [ ] `offer.modus` ∈ {`sitewide`, `staffeln_only`, `selektiv`} (fehlt der Key in alten Specs → als `sitewide` behandeln).
- [ ] `sale.code` ist in **JEDEM Modus optional** (leer = Preise werden direkt reduziert, keine Code-Kommunikation — siehe Mapping). Wenn gesetzt: ohne Leerzeichen, GROSSBUCHSTABEN. Sonderfall `sitewide` ohne Code: kein Fehler, aber im Validierungs-Report als bewusste Entscheidung bestätigen lassen („Sitewide ohne Code = Preise direkt gesenkt — bewusst so?").
- [ ] **Validierung je Modus:**
  - `sitewide`: `offer.rabatt_prozent` 1–90.
  - `staffeln_only`: `offer.rabatt_prozent` fehlt oder ist 0 (beides valide); mindestens **eine** Staffel mit `rabatt` > 0.
  - `selektiv`: `offer.rabatt_prozent` 1–90 (Standard-Rabatt für Sale-Produkte); mindestens **eine Größe** mit `im_sale: true` (der Sale-Scope liegt auf Größen-Ebene); jedes `rabatt_prozent_override` ist `null` oder 1–90.
- [ ] `offer.mov_eur` ≥ 0 (0 = kein MOV, explizit bestätigen lassen).
- [ ] Mindestens 1 Eintrag in `produkte[]` mit `name` UND mindestens einer Größe (`groessen[]`) mit `normalpreis_eur` > 0.
- [ ] **Größen-Preis-Pflicht:** Jede Größe mit `im_sale: true` hat `normalpreis_eur` > 0; Größen ohne Preis und ohne `im_sale` sind valide Info-Zeilen (z. B. 225-g-Pulver ohne Sale-Beteiligung — Preis vor Bau bei Rafael erfragen, falls sie doch auf die Seite soll).
- [ ] Genau **ein** Produkt mit `hero_angebot: true` (0 oder ≥2 → Rückfrage); `bundles[].hero_feature` darf beliebig oft `true` sein (Checkbox, kein Radio — Prioritäts-Regel siehe Mapping).
- [ ] `sale.theme.akzent_farbe` / `tint_farbe` = gültige Hex-Werte; `emoji` gesetzt.
- [ ] `sale.copy_lead` ist optional — leer = Claude formuliert den Lead selbst nach Playbook-Regeln (3.5) und flaggt ihn.
- [ ] Mindestens ein Kanal in `kanaele` auf `true` (bzw. `social_posts` > 0).
- [ ] Für **jedes Goodie** in `goodies.liste`: `name` nicht leer, `wert_eur` > 0 (0 → FLAG:ZAHL + Rückfrage), `schwellen_eur` enthält mindestens den Hauptmarkt (DE), `zeitfenster` ∈ {`sale`, `finale`}; `ueberraschung: true` nur bei `zeitfenster: "finale"` (bei `sale` erzwingt der Wizard `false`). Leere Liste = kein Goodie (valide).
- [ ] Wenn `influencer.aktiv: true`: `influencer.rabatt_prozent` > 0.
- [ ] Wenn `offer.finale` existiert: `specials`/`entfallen` = nicht-leere Strings; `rabatt_neu` = `null` oder 1–90; `rabatt_neu` < `rabatt_prozent` → Rückfrage (Rabatt-Senkung im Finale wäre kommunikativ heikel); Key fehlt komplett = keine Finale-Mechanik (valide — GWP aus `goodies` läuft unabhängig davon).

**Datums-Plausibilität:**
- [ ] `start` < `ende` (beide `YYYY-MM-DD`); Sale-Dauer = `ende − start + 1` Tage → bestimmt die Mail-Anzahl (1 Mail/Sale-Tag + Tease T−1, Playbook 8.1).
- [ ] Wenn `sale.verlaengerung` existiert: `verlaengerung.ende` > `sale.ende` (sonst STOPP); Verlängerungs-Dauer = `verlaengerung.ende − ende` Tage; ergänzt den Mail-Plan fix um **+3 Mails** (Playbook 8.1) und braucht eine ZWEITE Deadline-ISO (`verlaengerung.ende` + `T23:59:59` + Offset).
- [ ] `start` liegt in der Zukunft (heute prüfen!); wenn nicht → Rückfrage.
- [ ] `finale_tage` < Sale-Dauer und ≥ 1 (wenn mindestens ein Goodie `zeitfenster: "finale"` hat oder `offer.finale` existiert); Finale-Start = `ende − finale_tage + 1` muss ≥ `start` sein.
- [ ] Deadline-ISO bauen: `{{SALE_DEADLINE_ISO}}` = `ende` + `T23:59:59` + **lokaler Sommer-/Winterzeit-Offset** (Juli = `+02:00`, November = `+01:00`).

**Staffel-Konsistenz (`offer.staffeln`) — modusabhängig:**
- [ ] Nach `menge` aufsteigend sortiert (macht der Wizard schon), keine doppelte `menge`.
- [ ] **sitewide:** Eine Staffel mit `menge: 1` existiert und ihr `rabatt` == `offer.rabatt_prozent` (der 1er läuft über den Code — Abweichung → Rückfrage). Jede Staffel mit `menge` > 1 hat `rabatt` **>** `offer.rabatt_prozent` (sonst bricht das Argument „mehr Rabatt, als der Code geben würde") und die Rabatte steigen streng monoton.
- [ ] **staffeln_only:** Die `menge: 1`-Staffel hat `rabatt: 0` (oder fehlt) — 1er = Normalpreis; ein 1er mit Rabatt > 0 widerspricht dem Modus → Rückfrage. Rabatte der Paket-Staffeln steigen streng monoton.
- [ ] **selektiv:** Staffeln gelten nur für Sale-Produkte; Staffel-Rabatte > Standard-Rabatt wie bei sitewide.

**Bundle-/GWP-Konsistenz:**
- [ ] Jedes Bundle: `salepreis_eur` < `normalpreis_eur` und implizierter Rabatt ≥ `offer.rabatt_prozent` (sonst wäre der Code besser als das Bundle → Rückfrage).
- [ ] Bundle-`inhalt`-Produkte gegen `produkte[]`-Namen abgleichen (unbekannte Namen → FLAG:FAKTEN, nicht stillschweigend korrigieren).
- [ ] Jede Goodie-Schwelle > `mov_eur`; Schwellen-Länder ⊆ `maerkte.laender`; bei mehreren Goodies müssen die Schwellen eine sinnvolle Treppe ergeben (sale-Goodie unten, finale-Goodie oben — Widerspruch → Rückfrage).
- [ ] CHF-Felder (`goodies.liste[].schwellen_chf`, `produkte[].groessen[].preis_chf`) nur akzeptieren, wenn `CH` ∈ `maerkte.laender`; fehlen sie trotz aktivem CH → **kein Fehler**, CHF-Preise 1:1 aus EUR übernehmen.

**Ergebnis festhalten:** Validierungs-Report (OK / Rückfragen-Liste) als erste Antwort an Rafael, BEVOR gebaut wird — außer alles ist grün, dann direkt los.

### 1.2 Best-Practice-Presets: Preset nach einem Winning Sale aktualisieren

Der Wizard startet mit „Schritt 0": ein Dropdown mit 7 Best-Practice-Presets (Ostern, Muttertag, Sommer-Sale, Halloween, Black November, Nikolaus, New Year) plus JSON-Import. Die Presets sind **vorbefüllte Masken-Zustände, keine Spec-Erweiterung** — am Schema ändert sich nichts.

**So wird ein Preset nach einem Winning Sale aktualisiert:**
1. `sale-wizard.html` öffnen → `PRESETS`-Objekt in Script 1 (keyed by Slug: `ostern`, `muttertag`, `sommer`, `halloween`, `blacknovember`, `nikolaus`, `newyear`).
2. Die Werte des jeweiligen Objekts mit den echten Winning-Daten ersetzen (Termine jährlich anpassen — Ostern/Muttertag sind als fixe Beispiel-Termine mit Kommentar hinterlegt). Bewusst leere Felder (GWP-Stückzahl, GWP-Wert, Ziele) NUR mit echten Zahlen füllen — nie erfinden.
3. Committen. Fertig — kein Backend, kein Deploy-Schritt nötig.

**Sortiments-Erweiterung läuft genauso:** Neue Produkte werden NICHT im Formular angelegt, sondern als Eintrag in der `KATALOG`-Konstante ergänzt (id, Name, Packshot-Pfad in `assets/`, fixe Rezeptur, Größen mit Preisen) — danach sind sie in Schritt 3 anhakbar.

**Speichern/Laden-Kreislauf ohne Backend:** „⬇ sale-spec.json herunterladen" = Best Practice sichern; „📂 Eigene Spec laden (JSON-Import)" liest die Datei zurück in die Maske (Roundtrip-sicher via `specToData()`).

---

## 2. Mapping: Spec-Feld → Playbook-Variablen → Dateien

Jede Zeile ist ein Befehl: „Nimm diesen Spec-Wert, fülle damit diese `{{VARIABLEN}}` des Playbook-Registers und schreibe ihn in diese Dateien."

> **Nur Sortiments-Produkte:** Der Wizard führt den Glow25-Katalog (aus dem Shop-`CATALOG` in `cart.html` + `pdp-balance.html`) als Anhak-Liste — **es gibt keine freien Produkt-Eingaben mehr**. Katalog-Produkte bringen Packshots (vorbefüllt, editierbar), Preise, Größen und fixe Rezepturen mit (Pfade existieren in `assets/`). Sortiments-Erweiterungen laufen ausschließlich über die `KATALOG`-Konstante in `sale-wizard.html` (siehe 1.2).

| Spec-Feld | Playbook-Variable(n) | Beeinflusste Dateien / Stellen |
|---|---|---|
| `sale.name` | `{{SALE_NAME}}` | ALLE Seiten: Announcement-Bar, Hero-Kicker, Hub-H1, Footer-Sale-Zeile; `emails.html` (Absender-Story), `social.html`, `ads.html`, `briefings.html`, `macros.html`, alle `docs/` |
| `sale.typ` | `{{SALE_TYP}}` | **Erste Weiche des ganzen Baus** (Playbook 0.5). Feld definiert der Wizard; fehlt → `themen`. `themen` → alles wie Summer Glow (volle Palette, volle Bildwelt). `flash`/`produkt` → Detail-Zeilen direkt darunter |
| `sale.typ = "flash"` | Themen-Variablen **entfallen**: `{{KAMPAGNEN_MOTIV}}`, `{{KAMPAGNEN_GRADIENT_FARBEN}}`, `{{CAPTION_TONALITAET}}`, `{{SAISON}}`, `{{KERN_HOOK}}`/`{{FEIND_1..3}}` (kein Thema = kein Saison-Hook); `{{AKZENT_EMOJI}}` nur funktional (Bar), kein Emoji-Theming | **Design = pures Sale-Design:** Akzent = `--sale`-Rot, kein Motiv-System, keine Stimmungs-Verläufe; Countdown maximal prominent auf jeder Fläche. **Asset-Liste reduziert:** LP kann entfallen (CTA-Ziel = `plp.html`) — es entfallen `lp1.html`, `lp2.html`, `listicle.html`, `danke.html`, `briefings.html`/`influencer-plp.html`; gebaut werden **Shop-Layer** (`homepage.html`, `plp.html`, `pdp.html`+Klone, `cart.html`, `bundles.html`, `spar-abo.html`) + `emails.html` mit **genau 3 Mails statt N** (Start 08:00 / Reminder / Final Hours — Jobs nach Playbook 8.1, Mails 2/7/8) + `social.html` mit **2 Posts** (Launch + Final Hours); `macros.html`/`ads.html` nur wenn `kanaele` es verlangt. Dauer 1 bis mehrere Tage — Urgency trägt alles |
| `sale.typ = "produkt"` | LP-Basis wechselt: **`produkt-sale.html`-Muster statt lp1-Muster** | Kern-Asset = Longform-Produkt-Page nach Dramaturgie Playbook 0.5: indirekter Story-Einstieg → Wende → direkter Pitch → Timeline → Proof → **Staffel-Angebot NUR dieses Produkts** → ERST DANN Bundles → Garantie/FAQ. **Validierung: genau 1 Produkt in `produkte[]`, und es ist der Hero** (`hero_angebot: true`, siehe 1.1). **Bundles nach Pitch-Regel:** erscheinen NIE vor dem Einzelprodukt-Staffel-Angebot (überschreibt die Hero-Prioritäts-Regel unten). Rabatt-Modus typischerweise `selektiv`; Custom-Versionen für Kollagen Original/Plus/Intensiv/Balance geplant. **Copy-Quellen je Produkt (wörtlich verwenden, nicht neu texten):** Kollagen Intensiv → `docs/produkt-sales/kollagen-intensiv-copy.md` (vollständiger Advertorial-Longform-Text); Glow25 Balance → `docs/produkt-sales/glow-balance-copy.md` (vollständige Longform-Salespage „Tribiotika", Yazmina Cabrera — ⚠️ WIP: Preis-Platzhalter, Flags in der Kopfnotiz) + Struktur-Begleiter `docs/produkt-sales/glow-balance-decomposed.md`; Original/Plus folgen |
| `sale.motto` | `{{KAMPAGNEN_CLAIM}}`, Basis für `{{GWP_SLOGAN}}` | Homepage-Hero-H1, LP1/LP2-Hero, OG-Titles, Mail 1+2 Betreff-Umfeld, Social Post 1–2 |
| `sale.big_idea` | Basis für `{{KERN_HOOK}}`/`{{PROBLEM_HOOK}}`, `{{FEIND_1..3}}`, `{{ZIEL_BEGRIFF}}` | LP1 Problem-Sektion (Sektion 4), Homepage/PLP/PDP Saison-Kontext, Ads Angle B, Mail 3 (Story), `briefings.html` Kampagnen-Story — Hook steht **wortgleich** überall (Playbook 3.5) |
| `sale.copy_lead` | `{{COPY_LEAD}}` | **Der Eröffnungssatz**: LP1-Hero-Lead (erster Absatz unter der H1), Mail 1/2-Einstieg, Meta-Ad Primary Text (Angle A) — wortgleich übernehmen; **leer → Claude formuliert selbst** nach Playbook-Regeln (3.5, Kern-Hook) und markiert den Vorschlag mit `FLAG:COPY` |
| `sale.code` | `{{SALE_CODE}}` | Announcement-Bar-Chip, `promo-atc` (PDP), Cart-Code-Feld (vorausgefüllt), `em-codebox` jeder Mail ab Launch, Ads-UTM-Auto-Code, `macros.html` Offer-Fakten, LP1/LP2, FAQ. **Leer** (Preise direkt reduziert) → KEINE Code-Kommunikation: Bar/LP/Mails mit „Preise bereits gesenkt"-Framing (die Streichpreise tragen die Ersparnis), kein Code-Chip, kein Cart-Code-Feld, keine `em-codebox`, kein UTM-Auto-Code; Care-Makro „Code funktioniert nicht" entfällt komplett |
| `sale.start` | `{{SALE_START}}`, Anfang von `{{SALE_ZEITRAUM}}` | Versandplan `emails.html` (Tag 1 = start), Social-Plan-Termine, Ads-Schaltplan, Hero-Kicker |
| `sale.ende` | `{{SALE_ENDE}}`, `{{SALE_DEADLINE_ISO}}` (abgeleitet: `ende`+`T23:59:59+Offset`) | JEDE Countdown-Instanz (Bar, `promo-atc`-Mini, LP1 4-Einheiten-Countdown, `em-cd`) — EIN identischer ISO-String in allen Dateien; PLP `hero-deadline`; Sticky-CTA; Spar-Abo-Umdeutung („Der Code endet am … — dein Abo endet nie") |
| `sale.verlaengerung` | `{{VERLAENGERUNG_ENDE}}`, `{{VERLAENGERUNG_ZEITRAUM}}` (= `ende+1` bis `verlaengerung.ende`) | **Der klassische Verlängerungs-Move, komplett zeitgesteuert vorbereitet** (Gating-Muster Playbook 5.7, interne 🔒-Balken — geht erst NACH dem echten Ende live): (1) Announcement-Bar wechselt auf „VERLÄNGERT bis {{VERLAENGERUNG_ENDE}}"; (2) LP-/Cart-/`promo-atc`-Countdowns schalten auf die ZWEITE Deadline-ISO um (beide ISO-Strings in `docs/site-map.md` dokumentieren; Umschalt-Zeitpunkt = alte Deadline, danach zählt der Countdown auf `verlaengerung.ende`); (3) Mail-Plan **+3 Mails fix** (Playbook 8.1): „Verlängert!"-Announcement am MORGEN des ersten Verlängerungs-Tags + Last Call mittags + Final Hours abends am LETZTEN Verlängerungs-Tag; (4) Ehrlichkeits-Check: „keine Verlängerung"-Formulierungen der Hauptphase (LP1 Sektion 12) entschärfen sich NICHT von selbst → `FLAG:LEGAL` an der Countdown-Copy, Rafael entscheidet das Wording |
| `sale.finale_tage` | `{{GWP_TAGE}}`, `{{GWP_START_ISO}}`/`{{GWP_START}}` (= `ende − finale_tage + 1`, `T00:00:00+Offset`), `{{GWP_REVEAL_TAG}}` (= GWP-Start, 08:00) | `imFinale()`-Fenster im GWP-Gating-Script ALLER Seiten, Mail 6 (Reveal) Versandtag, Social Post 5, Ads Angle C (ab GWP-Start 00:01), `gwp-timebar`-Texte |
| `sale.theme.stimmung` | `{{KAMPAGNEN_MOTIV}}`, `{{CAPTION_TONALITAET}}`, `{{SAISON}}` | Motiv-System (Bild-Rahmen, Deko-Klassen) aller Kunden-Seiten, Bild-Captions, Social Visual-Direction, `docs/design-kit.md` |
| `sale.theme.akzent_farbe` | `{{SALE_FARBE}}` → `--sale` | `:root`-Token-Block **jeder neuen Seite** (ein Block, kopiert): Badges, Sale-Preise, Countdown-Bar, Cart-Count, GWP-Rahmen, Konfetti-Farben, `em-bar` |
| `sale.theme.tint_farbe` | `{{SALE_TINT_FARBE}}` → `--sale-tint` | dito: Du-sparst-Pills, Tint-Flächen, Codebox-Hintergründe. Der Wizard schlägt die Tint automatisch aus der Akzentfarbe vor (`ableitTint()`: gleicher Farbton, Lightness 94 %) — der Spec-Wert ist immer verbindlich, nie neu ableiten |
| `sale.theme.emoji` | `{{AKZENT_EMOJI}}` | Announcement-Bar, Hero-Kicker, Vorrats-Tag („{{AKZENT_EMOJI}} {{SAISON}}-Vorrat"), Mail-Betreffs, Social-Captions |
| `sale.theme.bildwelt` | `{{KAMPAGNEN_GRADIENT_FARBEN}}`, Saison-Stimmung aller `data-prompt`s, `{{VIDEO_ASSET}}`-Rezept | 3 Stimmungs-Verläufe im CSS, jede `photo-tile` (Prompt-Formel Playbook 7.3), Kampagnen-Video-Keyframes, OG-Images, Social-Visuals |
| `offer.modus` | `{{RABATT_MODUS}}` | **Steuert den ganzen Bau** (Playbook 4.0): `sitewide` → alles wie Summer Glow. `staffeln_only` → LP-Bestseller-Karten OHNE Code-Zeile, Announcement-Bar OHNE Code, stattdessen „Paket-Wochen"-Framing („Bis −X % im Paket"), Streichpreise NUR auf Staffel-/Bundle-Karten, Einzelpreise bleiben Normalpreis (keine `sale-badge--corner` auf 1er-Kacheln), Cart-Code-Feld entfällt. `selektiv` → Sale-Badges/Streichpreise NUR auf Produkten mit `im_sale: true`, PLP bekommt getrennte „Im Sale"-Sektion vor dem restlichen Sortiment, PDPs von Nicht-Sale-Produkten OHNE `promo-atc`-Block/Countdown-Promo, Megamenü-/Slider-Karten nur für Sale-Produkte mit Streichpreis |
| `offer.rabatt_prozent` | `{{RABATT_PROZENT}}` | Preisrechnung `einzelSale` (Abschnitt 4), alle `−X%`-Badges, `.badge-25`-Signet, Cart-Rabattzeile, Abo-Vergleichstabelle, Kombi-Move-Badge, Ads Angle A, Megamenü-Karten — bei `staffeln_only` fehlt der Key (kein sitewide-Rabatt); bei `selektiv` = **Standard-Rabatt der Sale-Produkte** (Override je Produkt geht vor) |
| `offer.finale.specials` | `{{FINALE_SPECIALS}}` | Zeitgesteuerte **gwp-gated-artige Sektionen** (gleiches Gating-Muster wie Beauty Bag, Playbook 5): je Special ein Block auf LP1/Homepage/Cart + Reveal-Mail-Baustein + Announcement-Bar-Wechsel im Finale — vor `{{GWP_START}}` NIRGENDS sichtbar, interne 🔒-`gwp-timebar` an jeder Stelle |
| `offer.finale.entfallen` | `{{FINALE_ENTFALLEN}}` | **Umgekehrtes Gating**: Element verschwindet im Finale (`imFinale()` → `el.remove()`); vorher Verknappungs-Copy am Element selbst („nur bis {{GWP_START}}") + Erwähnung in Halbzeit-/Last-Call-Mail — ehrlich ankündigen, hart enden |
| `offer.finale.rabatt_neu` | `{{FINALE_RABATT}}` | Preis-Neuberechnung für die Finale-Phase (zweite Preistabelle in `docs/site-map.md`, zeitgesteuert aktiviert) + `FLAG:LEGAL`/`FLAG:ZAHL` für die Doppel-Kommunikation (zwei Rabatt-Wahrheiten im selben Sale → Announcement-Bar, Badges, Mails müssen im Finale ALLE umschalten — grep-Check!) |
| `offer.staffeln` | `{{STAFFEL_3ER_PROZENT}}`/`{{STAFFEL_6ER_PROZENT}}` (bzw. je Staffel), `{{VORRAT_LABEL}}` an der größten | LP1 Bestseller-Hero (3 Staffel-Karten, größte = `feat`-Held), Zickzack-`pk-select`-Paketwahl (Radio-Values `base/base3/base6`), Drawer-**CATALOG** (`fixed:true` + `anchor` + `units` je Staffel-Id), PDP `qty-grid`, `cart.html`-CATALOG, FAQ-/Fußnoten-Ausnahmen („Staffelpakete vom Code ausgenommen"), Beutel-Fächer `data-count` |
| `offer.mov_eur` | `{{MOV_EUR}}`/`{{MOV_CENT}}` (=×100) | Cart-/Drawer-Totals (MOV **vor** Rabatt!), Meilenstein-Chip 1, `promo-atc`-Kleingedrucktes, LP2 Offer-Fakten-Chips, FAQ, `macros.html` (Code funktioniert nicht → MOV), `cta-sub` der Heroes |
| `offer.ausschluesse` | `{{AUSNAHMEN_LISTE}}` | 3-Ebenen-Regel (Playbook 3.5): *-Fußnote an jedem Hero-CTA, Ausnahme-Badges auf PLP-Tiles/PDP-Toggle, Cart-Markt-Fußnote + FAQ; `spar-abo.html`-Umdeutung (wenn „Spar-Abos" drin), `bundles.html`-Kommunikation, `macros.html` Block 4 |
| `produkte[].name` | `{{PRODUKT_1..4}}` (die 4 Zickzack-Produkte), CATALOG-`name` | PDP-Klone `pdp-*.html` (1 je Produkt), Megamenü-Karten, PLP-Tiles, Homepage-Slider, Cart-Recos, LP2-Bestseller-Grid — Namen NIE abkürzen (Regel 2) |
| `produkte[].groessen` | `{{GROESSEN}}`, `{{PREISLISTE}}` (Basis), `{{FUELLMENGE}}`, `{{GRUNDPREIS}}` (= Sale-Preis ÷ kg je Größe, kaufmännisch) | **Größen-Ebene ist die Preis- und Sale-Wahrheit** (je Eintrag: `fuellmenge`, `normalpreis_eur`, `im_sale`, optional `preis_chf`): (1) **Zuerst** Preistabelle je Größe in `docs/site-map.md` fixieren (Abschnitt 4), dann byte-identisch in alle Flächen; (2) PDP bekommt eine **Größenauswahl** (450 g/225 g), Grundpreis-Zeile je Größe (kein Gramm-Wert lesbar → Zeile entfällt); (3) `im_sale: false` → diese Größe OHNE jedes Sale-Element (kein Badge, kein Streichpreis, Normalpreis wortwörtlich) — **Sale-Badges/Streichpreise NUR an rabattierten Größen**; (4) PLP-/Megamenü-Karten zeigen „**ab X €**" = kleinster SALE-Preis über alle rabattierten Größen (Playbook 4.8); (5) Größe mit `normalpreis_eur: 0` und `im_sale: false` = reine Info (nicht bauen, außer Rafael liefert den Preis nach) |
| `produkte[].hero_angebot` | `{{HELD_PRODUKT}}`, `{{PACKSHOT_ASSET}}` | Bestseller-Hero (`id="angebot"`) auf LP1 + Homepage, Master-`pdp.html`, Beutel-Fächer-Packshot, Mail 2 Bestseller-Block, erster Zickzack-Block („Fundament") — genau EIN Produkt |
| **Hero-Prioritäts-Regel** (`hero_angebot` × `bundles[].hero_feature`) | LP-Sektionsfolge (dynamisch) | **Bundle-Hero + Produkt-Hero** → das BUNDLE führt die LP an (Bestseller-Block direkt nach dem Hero), das Hero-Produkt folgt weiter unten als eigener Feature-Block MIT Paketwahl/Staffeln; **nur Produkt-Hero** → Produkt oben (wie Summer Glow); **nur Bundle-Hero** → Bundle oben, Produkte im Zickzack; keins → Rückfrage (LP ohne Bestseller-Block ist schwach) |
| `produkte[].zusatzstoffe` | EFSA-Baustein-Auswahl (Playbook 3.3), Nährstoff→Produkt-Zuordnung | Benefit-Band (PLP), Wirkstoff-Karten (PDP), `benefit-claims`-/`review-claims`-Fußnoten (*¹ *² *³), EFSA-Fußnote (LP1 Sektion 14); leere Liste → „Ehrlich gesagt"-Kasten (claimloser Hauptwirkstoff). **Fixe Rezeptur aus der Wizard-`KATALOG`-Konstante** — Spec-Werte weichen nie davon ab (Konstante gewinnt, nicht abfragen) |
| `produkte[].monatsbedarf_packungen` | Zeitraum-Labels, `{{PREIS_PRO_TAG}}` | Karten-Label „1/3/6 Monate" = `menge × monatsbedarf` Monate (Regel 3), €/Tag-Anker („weniger als dein Espresso"), Mail 5 Rechen-Mail |
| `produkte[].packshot` | `{{PACKSHOT_ASSET}}` (je Produkt) | **Alle Produktbilder**: Megamenü-Karten, Homepage-Slider, PLP-Tiles, PDP-Galerie/Kaufbox, Beutel-Fächer, Cart-Recos, Mail-`em-prod`-Zeilen. Der Wizard befüllt das Feld automatisch mit dem Katalog-Pfad (alle Pfade in `assets/` verifiziert) — abweichender Wert = bewusst neues Foto; leer → `photo-tile` mit `data-prompt` + `[ASSET FEHLT]` (Playbook 7.3) |
| `produkte[].varianten` | `{{VARIANTEN_LISTE}}` | **PDP-Klone** (`pdp-*.html` je Variante) + Flavour-Sektionen (PLP/LP), „ab"-Präfix-Regel für Varianten-Preise (Playbook 4.3); leeres Array → keine Varianten-UI, nur Master-PDP |
| `produkte[].rabatt_prozent_override` | Produkt-eigener Rabatt (nur bei `selektiv`) | `null` → Standard `{{RABATT_PROZENT}}`; Zahl → ersetzt den Standard NUR für dieses Produkt in Preisrechnung, Badge („−40 %"), PDP-Kaufbox und Preisliste (`docs/site-map.md` je Produkt ausweisen!) — gilt für alle Größen des Produkts mit `im_sale: true` |
| `goodies.liste` | `{{GOODIE_LISTE}}` (Master) | Leer → KEINE Goodie-Sektionen, keine `gwp-gated`/`gwp-alt`, Drawer-Skala nur bis MOV, Mail 6 bekommt anderen Job (Rückfrage), Social Post 5 entfällt, Ads nur Angle A+B. **Mehrere Goodies** → Cart-/Drawer-Tracker mit MEHREREN Meilensteinen (Muster: Summer-Glow-Gamebar 30 €/79 € — MOV-Punkt, dann je Goodie ein Meilenstein nach Schwelle aufsteigend) |
| `goodies.liste[].zeitfenster` | Gating-Schalter je Goodie (Playbook 5.0) | `"sale"` → **offener Kaufanreiz ab Tag 1**: GWP-Tracker im Cart ab Tag 1, Kommunikation überall offen (Homepage/PLP/PDP/Mails ab Launch), KEIN Gating, kein Reveal, keine `gwp-timebar`. `"finale"` → komplettes zeitgesteuertes `gwp-gated`-Muster wie gehabt (Playbook 5.2–5.5, Fenster = `{{GWP_START_ISO}}`–Deadline) |
| `goodies.liste[].ueberraschung` | Reveal-Disziplin je Goodie (Playbook 5.4 + Regel 8) | Nur bei `zeitfenster: "finale"` möglich: `true` → KOMPLETTES Überraschungs-Muster (`.gwp-gated`/`.gwp-alt`, 🔒-`gwp-timebar`, `GWP_DEMO`-Flag, Mails 1–5 goodie-frei, Angle C erst ab Finale-Start, kein Bild-Leak); `false` → darf ab Tag 1 als „ab {{GWP_START}}" angekündigt werden, ist aber erst im Finale einlösbar |
| `goodies.liste[].name` / `.wert_eur` | `{{GWP_NAME}}` / `{{GWP_WERT_EUR}}` (je Goodie) | Cart-`gwp-card`, Drawer-Meilenstein + Geschenk-Zeile, PDP `gwp-hint`-Lücken-Rechner, Homepage-Tease, LP1-FAQ, Mail 6–8, Ads Angle C, `macros.html` Block 2; Pflicht-Formel „(Wert X €)" in JEDEM Vorkommen, Geschenk-Zeile Streichwert → 0,00 € |
| `goodies.liste[].schwellen_eur` | `{{GWP_SCHWELLE_EUR}}`/`{{GWP_SCHWELLE_CENT}}` (je Goodie, Hauptmarkt DE), `{{GWP_SCHWELLEN_JE_MARKT}}` | Cart-/Drawer-Rechnung (Schwelle **nach** Rabatt!), Markt-Fußnoten-Tabelle in `cart.html`, `briefings.html` Markt-Kapitel |
| `goodies.liste[].stueckzahl` | `{{GWP_STUECKZAHL}}` (je Goodie) | **Ehrliche Verknappungs-Copy**: LP1 (Formel Playbook 5.1), Reveal-Mail, Cart-Karte; `null` → **Rückfrage an Rafael** bzw. Platzhalter + `FLAG:ZAHL` — nie erfinden |
| `goodies.liste[].inhalt` | `{{GWP_INHALT}}` (je Goodie) | Reveal-Mail (was drin ist), Cart-Goodie-Karte, `macros.html` Goodie-Block; Angaben vor Live-Gang verifizieren → `FLAG:FAKTEN` |
| `goodies.liste[].schwellen_chf` (+ `produkte[].groessen[].preis_chf`) | `{{CHF_SCHWELLE}}` (+ CHF-Preise) | **CH-Preisdarstellung**: Schwellen-/Preisanzeige im CH-Markt, Cart-Markt-Fußnote, `briefings.html` CH-Kapitel; Felder existieren nur wenn `CH` ∈ `maerkte.laender` UND Wert gesetzt — **fehlen sie: CHF 1:1 aus EUR übernehmen (kein Fehler)** |
| `bundles[].name` + `.inhalt` | `{{BUNDLE_NAME}}` | `bundles.html`, LP1 Sektion 8 (Bundle-Sonderfall, vertraulicher Ton), CATALOG-Eintrag, PLP-Tile mit Ausnahme-Badge, FAQ |
| `bundles[].normalpreis_eur` + `.salepreis_eur` | Festpreis + `anchor` | CATALOG: `fixed:true`, `price = salepreis` (Cent), `anchor = normalpreis` (Cent); „Schon fertig gerechnet"-Badge — NIE „bereits eingepreist" (Regel 5); zählt zu MOV/GWP, NICHT zum Code-Rabatt |
| `bundles[].hero_feature` | `{{BUNDLE_HERO_LISTE}}` (Playbook 4.8) | `true` → prominente **Feature-Plätze**: eigene Homepage-Feature-Sektion, PLP-Featured-Kachel ganz oben, Bundle-Bestseller-Block auf der LP (Position nach Hero-Prioritäts-Regel oben), eigener Mail-Absatz, Ads-Carousel-Slot; `false` → nur normale PLP-/`bundles.html`-Präsenz. **Ersetzt NIE das Produkt-Hero** (`hero_angebot`) — beide koexistieren nach der Prioritäts-Regel; mehrere hero_feature-Bundles erlaubt |
| `maerkte.laender` | `{{GWP_SCHWELLEN_JE_MARKT}}`-Zeilen, Markt-Scope | Cart-Markt-Fußnote, `briefings.html` Markt-Kapitel je Land, Versand-/Legal-Hinweise — Regel 6: KEINE Ländernamen in Launch-Auslobungen der Kunden-Copy |
| `maerkte.sprachen` | Lokalisierungs-Scope | Demo-Paket entsteht auf Deutsch (Regel 4); weitere Sprachen als TODO-Liste in `docs/campaign-brief.md` + Hinweis in `briefings.html`; Deadline-ISO-Offsets je Markt prüfen |
| `influencer.aktiv` | Schalter Creator-Track | `true` → `influencer-plp.html` + Influencer-Kapitel in `briefings.html` + Ads-Audience-Ausschluss („wer 30 % kennt, klickt keine 25 %"); `false` → beide Dateien weglassen, Ausschluss-Zeile in `ads.html` streichen |
| `influencer.rabatt_prozent` | `{{INFLUENCER_RABATT_PROZENT}}`, `{{INFLUENCER_CODE_MUSTER}}` (= `NAME{rabatt}`) | `influencer-plp.html`-Codebox, `briefings.html` Code-Setup, `macros.html` (Code-Kombination → Nein) — muss > `offer.rabatt_prozent` sein |
| `kanaele.shop_sale_layer` | Asset-Gruppe Shop | `true` → `homepage.html`, `plp.html`, `pdp.html` + Klone, `cart.html`, `spar-abo.html`, `bundles.html`, `wissenschaft.html`, `ueber-uns.html` (Playbook 1 + 2.1–2.5) |
| `kanaele.landingpage_long` | Asset LP1 | `true` → `lp1.html` mit 14-Sektionen-Dramaturgie, Cart-Drawer, `?vn=`-Personalisierung, Gamification (Playbook 2.6 + 4.6/4.7) |
| `kanaele.email_pro_tag` | Asset Mails | `true` → `emails.html`: (Sale-Dauer + 1) Mails nach Job-Tabelle Playbook 8.1 (Demo: 8 bei 7 Tagen), Versandplan, Segmente, KPI-Kette |
| `kanaele.social_posts` | Asset Social (Anzahl) | > 0 → `social.html` mit genau N Posts nach Dramaturgie Playbook 8.2 (bei N ≠ 7 Bogen stauchen/strecken: Tease → Launch → Mid → GWP → Final bleibt); 0 → Datei weglassen |
| `kanaele.paid_ads` | Asset Ads + Kurz-LP | `true` → `ads.html` (3 Angles, RSA, UTM/Auto-Code, Ausschlüsse, Testing-Matrix) **und** `lp2.html` (Cold-Zielseite, Playbook 2.7); `false` → beide weglassen |
| `kanaele.care_makros` | Asset Care | `true` → `macros.html` (Ton-Spickzettel, Offer-Fakten aus Spec, 4 Makro-Blöcke, Playbook 8.5) |
| `kanaele.influencer_briefings` | Asset Briefings | `true` UND `influencer.aktiv` → `briefings.html` (Playbook 8.4); ohne `influencer.aktiv` → Rückfrage (Widerspruch) |
| `ziele.umsatz_eur` | Kampagnen-Ziel (nur intern) | `docs/campaign-brief.md`, Hub-Status — NIE in Kunden-Copy |
| `ziele.aov_eur` | `{{AOV_ZIEL}}` | KPI-Kette in `emails.html` (Mail 5 = stärkster AOV-Hebel), Testing-Matrix in `ads.html`, Staffel-Dramaturgie-Begründung im Brief |

### 2.1 Abgeleitete Werte (nicht in der Spec — selbst bauen oder nachfragen)

| Variable | Herkunft |
|---|---|
| `{{SALE_ZEITRAUM}}` | aus `start`/`ende` formatieren („16.–22. Juli") |
| `{{SALE_DEADLINE_ISO}}`, `{{GWP_START_ISO}}` | Regeln oben (Abschnitt 1.1 / Mapping `finale_tage`) |
| Kampagnen-Slug + `{{CART_STORAGE_KEY}}` | aus `sale.name` ableiten (z. B. „Halloween Glow" → `hw_cart`) — NIE den Key eines laufenden Sales wiederverwenden |
| `{{KERN_HOOK}}`, `{{FEIND_1..3}}` | aus `big_idea`/`stimmung` texten + `FLAG:STUDIE` |
| `{{GWP_STUECKZAHL}}` | in der Spec (`goodies.liste[].stueckzahl`, je Goodie); nur wenn dort `null` → **Rückfrage an Rafael** (ehrliche Verknappung braucht echte Zahl) |
| `{{GRUNDPREIS}}` | rechnen JE GRÖSSE: Sale-Preis (1er) ÷ `groessen[].fuellmenge` in kg, kaufmännisch auf den Cent (z. B. 29,99 € / 450 g → „66,64 € / kg") |
| `{{VORNAME_FALLBACK}}` | Standard „Glowie", außer Rafael sagt anderes |
| `{{VERSAND_FREI_EUR}}`, `{{GARANTIE_TAGE}}`, `{{ABO_RABATT_M}}`/`{{ABO_RABATT_Q}}`, `{{MWST_SATZ}}` | „lt. Shop" — aus Live-Shop/Kanon übernehmen, sonst Rückfrage + `FLAG:FAKTEN` |

---

## 3. Bau-Reihenfolge in 3 Wellen

**Grundprinzip:** erst Fundament, dann parallel bauen, dann QA. **Nie zwei Agenten auf derselben Datei.** Gemeinsame Quellen (`docs/`, Token-Block, CATALOG-Definition) entstehen in Welle 1 und sind ab Welle 2 **read-only**.

### Welle 1 — Foundation (sequenziell, EIN Agent)

1. **Ort anlegen:** neuer Kampagnen-Ordner (z. B. `~/Desktop/Frenk/sales/{{slug}}/` oder neues Repo — bei Unklarheit Rafael fragen). NIE in einen bestehenden Sale-Ordner bauen (Abschnitt 6).
2. `docs/sale-spec.json` ablegen (die validierte Spec).
3. `docs/campaign-brief.md` aus der Spec generieren (Struktur wie im Summer-Glow-Repo).
4. `docs/site-map.md` mit **fixierter Preisliste**: für jedes Produkt Normalpreis / Sale-Preis / Staffel-Festpreise nach Abschnitt 4 rechnen, für Bundles Festpreis + Anker — DANACH wird nirgends mehr gerechnet, nur noch kopiert. Asset-Herkunft (CDN vs. generiert) als Tabelle anlegen.
5. `docs/design-kit.md` + kanonischer `:root`-Token-Block mit `--sale: {{akzent_farbe}}`, `--sale-tint: {{tint_farbe}}` (Rest marken-invariant, Playbook 6.2).
6. `docs/nav-footer-kanon.md` aus dem Summer-Glow-Repo **kopieren** (byte-identisch — nur Sale-spezifische Zeilen wie `.foot-sale`-Text und Megamenü-Preise auf die neue Spec anpassen und das als einzige Änderung dokumentieren).
7. **CATALOG-Definition** (Id → name, price in Cent, img, anchor/units/fixed) einmal zentral in `docs/site-map.md` festschreiben — Welle-2-Agenten kopieren sie wörtlich in `lp1.html` und `cart.html`.
8. `<kampagnen-slug>.html` (Hub, z. B. `summer-glow-sale.html`) als Skelett mit Karten für alle geplanten Assets (Status „in Arbeit"). **Nie `index.html` verwenden** — die Root-URL `/` ist per `vercel.json`-Rewrite dem Sale-Wizard (`sale-wizard.html`) vorbehalten; im Wizard die Kampagnen-Link-Karte (Sektion „LINK ZUR AKTUELLEN KAMPAGNE") auf den neuen Hub zeigen lassen.

### Welle 2 — Asset-Gruppen (parallel, EIN Agent pro Dateigruppe)

Jeder Agent erhält: Spec + Playbook + `docs/`-Kanon + Verweis auf die Summer-Glow-Referenzdatei(en) als Struktur-Vorlage. Dateigruppen (nur bauen, was `kanaele` aktiviert):

| Agent | Dateien | Referenz |
|---|---|---|
| **A — Shop-Layer** | `homepage.html`, `plp.html`, `pdp.html` + `pdp-*.html`, `cart.html`, `spar-abo.html`, `bundles.html`, `wissenschaft.html`, `ueber-uns.html` | Playbook 2.1–2.5, gleichnamige Summer-Glow-Dateien |
| **B — LP + Mails** | `lp1.html`, `lp2.html`, `emails.html` | Playbook 2.6/2.7/8.1 |
| **C — Channels** | `social.html`, `ads.html`, `briefings.html`, `influencer-plp.html`, `macros.html` | Playbook 8.2–8.5 |

**Bau-Wellen-Hinweis je Sale-Typ (`sale.typ`, Playbook 0.5):**
- `themen` → 3 Wellen exakt wie beschrieben.
- `flash` → Welle 1 ohne Motiv-/Bildwelt-Teile im `design-kit.md` (nur `--sale`/`--sale-tint`-Token); Welle 2 schrumpft auf Agent A (Shop-Layer) + EINEN kombinierten Agent B/C (`emails.html` mit 3 Mails + `social.html` mit 2 Posts) — kein LP-Agent; Welle 3 unverändert.
- `produkt` → Agent B baut die `produkt-sale.html`-Page (statt `lp1.html`) als Kern-Asset ZUERST; Agent A baut den Shop-Layer nur um das eine Produkt (PDP-Klon, PLP-Scope wie `selektiv`); Welle-3-Preis-Simulation zusätzlich mit den Bundle-nach-Pitch-Fällen.

Regeln für Welle 2:
- **Datei-Exklusivität:** kein Agent fasst Dateien eines anderen an; der Hub (`<kampagnen-slug>.html`) und `docs/` sind in Welle 2 für ALLE tabu.
- Preise, Deadline-ISO, CATALOG, Nav/Footer: NUR kopieren aus `docs/` — nie neu rechnen oder umformulieren.
- Jeder Agent liefert am Datei-Ende die FLAG-Sammel-Liste „WAS DU NOCH BRAUCHST" (Playbook 3.2).

### Welle 3 — QA + Übergabe (sequenziell, EIN Agent)

1. Hub `<kampagnen-slug>.html` finalisieren (jedes Asset verlinkt, Status aktualisiert); Hub-Chip auf jeder Seite prüfen.
2. **Playbook-Checkliste Abschnitt 9 komplett abarbeiten** (Technik / Copy & Compliance / Konsistenz) inkl. der Greps (`GWP_DEMO`, Deadline, „Dose", „bereits eingepreist", `font-serif`).
3. **Browser-Smoke-Test:** jede Seite laden, Console fehlerfrei, Countdown tickt, Drawer/Cart-Rechnung mit den Fällen aus Playbook 9 („Preis-Simulation"), GWP-Vorschau-Button, `?vn=`-Test, mobil (<640 px) Sticky-CTA.
4. FLAG-Listen aller Dateien zu EINER Rückfragen-Liste für Rafael aggregieren.
5. **Commit/Push** (nur wenn das Ziel ein Repo ist): nur die eigenen neuen Dateien gezielt stagen — **nie `git add -A`, nie force-push** (Rafael arbeitet parallel). Commit-Message: `{{SALE_NAME}}: komplettes Kampagnen-Paket aus sale-spec.json`.
6. Übergabe an Rafael: Hub-Link + Validierungs-/Flag-Report + Abweichungen vom Playbook (falls es welche mit Begründung gab).

---

## 3.5 Hub-Paket (Pflicht-Deliverable ab jetzt)

Jeder künftige Sale-Build liefert **zusätzlich** zum Kampagnen-Repo ein Paket ins Hub-Repo (`~/Desktop/Frenk/glow25-hub`), damit Review, Klaviyo-Push und Go-Live über Mission Control laufen. Verbindliches Schema für alles Folgende: `docs/sale-control-kontrakt.md` **im Hub-Repo**. Referenz-Beispiel: `data/sales/summer-glow-25/` im Hub-Repo.

**1. Sale-Registry `data/sales/<slug>/sale.json`** (Kontrakt §1) — Kurzform des Schemas:

```jsonc
{
  "slug": "…",                    // URL-safe; = Asana-Task-Präfix + Klaviyo-Namenspräfix
  "name": "…", "emoji": "…",
  "status": "review",             // draft | review | ready | live | archiviert (informativ)
  "kampagnen_site": "https://…", "hub_seite": "https://…",
  "spec": { /* komplette sale-spec.json */ },
  "asana": { "project": "…", "section": "…" },
  "deploy": { "evergreen_theme_id": "…", "sale_theme_name": "…", "manifest_metafield": { … } },
  "assets": [ { "id": "…", "titel": "…", "typ": "seite|mail|shopify", "gruppe": "…", "url|mailId": "…" } ]
}
```

Regeln: `assets[].id` ist der Schlüssel überall; kein Asset ohne Registry-Eintrag — das Review-Grid rendert 1:1 diese Liste.

**2. Spec-Kopie `data/sales/<slug>/spec.json`** — die validierte Spec, identisch mit `docs/sale-spec.json` im Kampagnen-Repo.

**3. E-Mail-Paket `data/sales/<slug>/emails.json` + `emails/*.html`** (Kontrakt §2). Die Body-Dateien folgen dem `renderEmail()`-Kontrakt (`api/_lib/email.js` im Hub-Repo):
- NUR der Body-Anteil — kein `<html>`, **kein Footer**, keine Signatur (hängt renderEmail an).
- Ausschließlich Klassen aus `EMAIL_CSS` (`.mail-fig`, `.quote`, `.offer`, `.mail-cta` + `.btn`, `.cta-sub`, `.ps`, `.hl`, `.faq`, …); alles linksbündig.
- Personalisierung in Klaviyo-Syntax: `{{ first_name|default:"Glowie" }}` — niemals `{{Vorname}}`.
- Links und Bilder NUR absolut (Kampagnen-Site bzw. Storefront), keine relativen Pfade.

**4. Asana-Review-Tasks** — Projekt „✅ Sale Reviews" (GID `1216280349319848`), **eine Section pro Sale**, ein Task pro Asset mit dem exakten Namen `HUB · <slug> · <asset-id>` (Kontrakt §6). Anlage per Script/CLI beim Build; Projekt-/Section-GIDs gehören in die `sale.json`.

**5. Theme-Repo-Build** — im Theme-Repo (`glow25-custom-theme`) den Sale-Build ausführen: `scripts/sale/sale-build.mjs <spec>` (erzeugt Sale-Theme, Discounts, DRAFT-Produkte und das Deploy-Manifest, Kontrakt §3/§7). Das Sale-Theme = **Evergreen-Theme + Overlay** — die Basis (`theme/`) wird NIE für einen Sale neu gebaut; das Overlay (`scripts/sale/overlay.mjs`) bringt die **Sale-Kaufbox-Elemente aus der Spec** ein (Corner-Badge, display-only-Streichpreis ohne `compare_at`, PDP-Countdown, „Abo ausgenommen"-Marker, Vorrats-Staffel-Kacheln — Playbook 11, Bau-Spec `glow25-custom-theme/docs/theme-fidelity-spec.md`). **Einmalige Voraussetzung:** Der Evergreen-Abo-Umschalter (Einmalkauf ↔ Spar-Abo) ist über Shopify Selling Plans funktional und setzt **einmal pro Store** die Shopify-Subscriptions-App + Selling Plans voraus (Setup 3.6; App-Install VOR der Selling-Plan-Anlage). Ohne Pläne bleibt der Abo-Tab ausgeblendet (kein Bruch) — der Sale-Build läuft trotzdem durch.

Ohne komplettes Hub-Paket gilt der Sale-Build als **nicht abgeschlossen** — Preflight und Go-Live im Hub setzen Registry, Mails und Review-Tasks voraus.

---

## 3.6 Spar-Abo einrichten (einmalig — Store-Setup, nicht pro Sale)

Der Evergreen-Abo-Umschalter (Einmalkauf ↔ Spar-Abo, Playbook 2.3 + 11) ist im Theme bereits **selling-plan-ready**. Damit er live funktioniert, ist EINMALIG pro Store dieser Setup nötig — **in dieser Reihenfolge**:

1. **Shopify-Subscriptions-App installieren** (kostenlos, Shopify App Store). Rafael-Schritt (OAuth, 1 Klick — geht NICHT per API). Muss VOR Schritt 2 laufen, sonst Owner-Konflikt bei den Plänen.
2. **Selling Plans anlegen und an die Kollagen-Produkte hängen:** „Monatlich −15 %" und „Vierteljährlich −25 %" (die App-UI besitzt die Pläne → korrektes Recurring-Billing).
3. **Fertig — das Theme zieht automatisch:** Sobald Pläne an einem Produkt existieren, erscheint der Abo-Tab in der Kaufbox von selbst; ohne Pläne bleibt er ausgeblendet — das Theme bricht nie (Graceful Fallback).

Details/Anker der Theme-Seite: `glow25-custom-theme/docs/theme-fidelity-spec.md` (Abschnitt A + D). Dieser Setup ist ein **Store-Zustand, kein Sale-Deliverable** — er wird nicht pro Sale wiederholt.

---

## 4. Preis-Berechnungs-Regeln (mit Beispielrechnung)

**Grundregeln (Playbook 4.1/4.2):**
1. Rechenbasis immer **Cent-Integer**, nie Float-Euro. Anzeige: `(c/100).toFixed(2).replace('.', ',') + ' €'`.
2. **1er = Normalpreis**, Rabatt via Code: `einzelSale = Math.round(preisCent × (1 − rabatt_prozent/100))` — kaufmännisch auf den Cent.
3. **Staffeln (menge > 1) = FESTPREISE:** `fest = Math.round(menge × preisCent × (1 − staffel.rabatt/100))`, `anchor = menge × preisCent`. Im CATALOG `fixed:true` — vom Code ausgenommen, zählen aber voll zu MOV und GWP-Schwelle.
4. **Pro-Packung-Anzeige** = `Math.round(fest / menge)` — NUR Anzeige; gerechnet wird immer mit `fest` (sonst Rundungsdrift).
5. **€/Tag** = `fest / (menge × monatsbedarf_packungen × 30)` Cent, Anzeige „ab X,XX € am Tag".
6. **Bundles:** `price = salepreis_eur × 100`, `anchor = normalpreis_eur × 100`, `fixed:true` — Werte aus der Spec übernehmen, NICHT selbst rechnen.

**Beispiel — Kollagen Plus, Normalpreis 39,99 €, Staffeln 1/25 %, 3/30 %, 6/35 %, Monatsbedarf 1:**

| Paket | Rechnung | Ergebnis | Anzeige |
|---|---|---|---|
| 1er (Code) | `round(3999 × 0.75)` = 2999 | **29,99 €** | Streich 39,99 € → 29,99 € „mit Code" |
| 3er (fest) | Anker 3×3999 = 11997; `round(11997 × 0.70)` = 8398 | **83,98 €** (−30 %) | „3 Monate": 28,00 €/Packung (`round(8398/3)`=2799 → 27,99 €*), gesamt 83,98 € statt ~~119,97 €~~, du sparst 35,99 € |
| 6er (fest) | Anker 6×3999 = 23994; `round(23994 × 0.65)` = 15596 | **155,96 €** (−35 %) | „6 Monate" (Vorrats-Held): 25,99 €/Packung (`round(15596/6)`=2599), gesamt 155,96 € statt ~~239,94 €~~, du sparst 83,98 €; ≈ `15596/180` = 86,6 Cent → „ab 0,87 € am Tag" |

*Kaufmännische Rundung heißt: `Math.round` auf den Cent — 8397,9 Cent → 8398; die Pro-Packung-Anzeige rundet den Festpreis-Bruchteil, deshalb kann `Anzeige × menge` um 1–2 Cent vom Festpreis abweichen. Das ist okay, weil IMMER der Festpreis die rechnende Größe ist (Cart, Drawer, „Du sparst heute").

**Totals im Cart/Drawer (verbindlich, Playbook 4.7):** MOV auf Bestellwert VOR Rabatt; Code-Rabatt NUR auf nicht-fixed Positionen; GWP-Anspruch NUR wenn Code aktiv UND Summe NACH Rabatt ≥ Schwelle; „Du sparst heute" = Code-Rabatt + Σ(`anchor − price`) aller fixed-Positionen + GWP-Wert (nur wenn Geschenk im Cart). Diese 4 Fälle in Welle 3 durchrechnen.

---

## 5. Was IMMER Rückfrage an Rafael braucht

**Bau-Blocker (STOPP vor Welle 1):** fehlende Pflichtfelder, Datums-Widersprüche, Staffel-Inkonsistenz (Abschnitt 1.1), unklarer Ziel-Ort (Ordner vs. Repo).

**Kein Blocker — bauen + flaggen (Playbook 3.2, „nie entschärfen"):**
- **Fehlende Packshots/Assets:** `photo-tile` mit komplettem `data-prompt` + `[ASSET FEHLT]`; CDN-Kandidaten in `docs/site-map.md` notieren.
- **Unklare/unbelegte Claims:** stärkste Formulierung schreiben + `FLAG:STUDIE`; EFSA-Bausteine nur für die in `zusatzstoffe` gelisteten Nährstoffe verwenden — nie erfinden.
- **Zahlen ohne Quelle** (Kundenzahl, „zum ersten Mal", Bewertungs-Counts, GWP-Stückzahl): übernehmen bzw. Platzhalter + `FLAG:ZAHL`.
- **Rechtliches** (GWP behalten bei Retoure, Garantie-Wortlaut, Markt-Regeln): `FLAG:LEGAL`.
- **Produktdaten** (Grundpreise, Inhalt, Verzehrempfehlung): gegen Live-PDP prüfen, sonst `FLAG:FAKTEN`.
- **Beispiel-Testimonials:** immer „(Beispiel)" + `FLAG:ECHTE STIMMEN`.

Alle Flags landen in der Sammel-Liste je Datei UND aggregiert im Übergabe-Report (Welle 3, Punkt 4). Copy wird NIE eigenmächtig abgeschwächt — Rafael entscheidet händisch.

---

## 6. Abgrenzung: Bestehende Sales bleiben unangetastet

- **Kein Byte in bestehenden Kampagnen-Ordnern ändern** (z. B. `summer-glow-sale/`). Die Summer-Glow-Dateien sind Lese-Vorlage, nie Schreib-Ziel.
- Neues Paket = **eigener Ordner/Repo mit eigenen Seiten** (Welle 1, Punkt 1) — auch wenn sich Zeiträume überlappen würden.
- Eigener `{{CART_STORAGE_KEY}}` mit neuem Kampagnen-Präfix, damit Warenkörbe zweier Sales nie kollidieren.
- Kanon-Dateien (`nav-footer-kanon.md`, Token-Block) werden **kopiert**, nicht referenziert/verschoben — jede Kampagne ist self-contained.
- Im Git-Fall gilt zusätzlich: nur eigene neue Dateien stagen, nie `git add -A`, kein force-push (Rafael arbeitet parallel im Repo).

---

*Stand: 3.7.2026 — passend zu `sale-wizard.html` (Schema aus `buildSpecFromData()`: Sale-Typ `sale.typ` themen/flash/produkt (fehlt → themen), Rabatt-Modi, optionaler Code, Sortiments-Katalog inkl. Balance, Größen mit Sale-Scope (`groessen[]`), fixe Rezepturen, Goodie-Liste mit Zeitfenster, Bundle-Hero-Features, Copy-Lead, Auto-Tint, Finale-Mechanik, Verlängerung, Best-Practice-Presets) und `docs/sale-playbook.md` (Summer-Glow-Extraktion). Referenz-Spec-Update dokumentiert: Summer-Glow-Prefill nutzt jetzt `groessen[]` (450 g im Sale, 225 g ohne Preis/`im_sale:false`), Rezeptur „Kollagen Pulver — Das Original" = Vitamin C (vorher leer) und `bundles[].hero_feature:true` fürs Summer Bundle. Ergänzt (5.7.2026): 3.5 Theme-Repo-Build um Kaufbox-Fidelity (Sale-Theme = Evergreen + Overlay, Sale-Kaufbox-Elemente aus der Spec) + einmalige Selling-Plan-Voraussetzung; neuer Abschnitt 3.6 „Spar-Abo einrichten (einmalig)" (Shopify-Subscriptions-App → Selling Plans → selling-plan-ready). Bau-Spec: `glow25-custom-theme/docs/theme-fidelity-spec.md`.*
