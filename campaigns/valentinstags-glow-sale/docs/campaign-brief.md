# Valentinstags Glow Sale 2027 — Campaign Brief (Single Source of Truth)

> Basis-Spec: `docs/sale-spec.json` · Regelwerk: `docs/sale-playbook.md` + `docs/sale-builder-anleitung.md`
> Referenz-Muster: Summer-Glow-Sale-Paket (Juli 2026)

---

## 1 · Offer-Fakten (kompakt & verbindlich)

### Kern-Mechanik

| Fakt | Wert |
|---|---|
| **Kampagne** | Valentinstags Glow Sale (Flash), Motto „Liebe geht durch die Haut" |
| **Sale-Typ** | `flash` — kein Saison-Thema; Urgency trägt alles, LP1 optional aber Long-LP aktiv |
| **Zeitraum** | Do **11. – Mo 15. Februar 2027** (5 Tage) |
| **Deadline-ISO** | `2027-02-15T23:59:59+01:00` (Europe/Berlin Winterzeit) |
| **Märkte** | DE · AT · CH (Sprache: de) |
| **Rabatt** | **25 % sitewide** mit Code **`LOVE25`** · Staffeln 3er = 30 % · 6er = 35 % (Fest-Preise, vom Code ausgenommen, zählen aber zu MOV & GWP) |
| **MOV** | Mindestbestellwert **30 €** (vor Rabatt) |
| **Ausschlüsse** | Spar-Abos · Bundles (Bundles: 25 % bereits eingepreist als Festpreis) |
| **Umsatz-Target** | `0` — Rafael, `FLAG:ZAHL` |
| **AOV-Target** | `0` — Rafael, `FLAG:ZAHL` |
| **Copy-Lead** | „Die längste Beziehung deines Lebens führst du mit deiner Haut. Zeit, sie zu feiern." |

### GWP-Finale: Valentins-Überraschung (letzte 2 Tage)

| Fakt | Wert |
|---|---|
| **Fenster** | Sa **14. – Mo 15. Februar** (2 Tage) — `2027-02-14T00:00:00+01:00`–Deadline |
| **Reveal-Tag** | Sa 14.2., 08:00 (Mail 5) |
| **Geschenk** | **Valentins-Überraschung** (Inhalt geheim, wird am Reveal-Tag konkret benannt) |
| **Schwelle DE** | **69 € nach Rabatt** — automatisch im Warenkorb |
| **AT/CH** | Schwelle 69 € (EUR) übernehmen, CHF 1:1 aus EUR (`FLAG:LEGAL` CH-Markt) |
| **Wert** | `wert_eur: 0` → `FLAG:ZAHL` — Rafael muss einen Ausgewiesenen Wert setzen (Playbook 5.1: Formel „(Wert X €)") |
| **Inhalt** | leer → `FLAG:FAKTEN` — Rafael muss den Inhalt für Reveal-Mail, Cart-Card & Care-Makro liefern |
| **Stückzahl** | `null` → `FLAG:ZAHL` — echte Limitierung muss vorliegen (Playbook 5.1: „gut X, wenn weg, dann weg"); NIE erfinden |
| **Überraschung** | `true` → volle Reveal-Disziplin: vor 14.2. NIRGENDS erwähnen (Mails 1–4 goodie-frei; Ads-Angle C erst 14.2., 00:01; kein Bild-Leak) |

### Influencer-Track

- **Aktiv:** ja — 30 % persönlicher Code (`NAME30`), auto-applied via UTM
- **Ausschluss aus 25 %-Ads:** Influencer-Audiences aus Angle A/B raus („wer 30 % kennt, klickt keine 25 %")
- **Assets:** `influencer-plp.html` + `briefings.html` (DACH-Kapitel)

### Ausschlüsse & Regeln (verbindlich für Copy/FAQ/Care)

1. **Spar-Abos vom Sale ausgenommen** — offensiv umgedeutet („Dein Abo ist der Dauer-Sale, das ganze Jahr")
2. **Bundles vom Code ausgenommen** — Rabatt bereits eingepreist als Festpreis (kein Doppelrabatt), Bundles zählen aber voll zu MOV & GWP-Schwelle
3. **Kein Code-Stacking** — LOVE25 nicht mit anderen Codes kombinierbar
4. **Hero-Prioritäts-Regel (Playbook 4.8):** Bundle „Für sie" (`hero_feature: true`) + Kollagen Intensiv (`hero_angebot: true`) → das Bundle führt die LP an (Bestseller-Block direkt nach dem Hero), Kollagen Intensiv folgt als eigener Feature-Block MIT Paketwahl weiter unten

---

## 2 · Story & Hooks

### Big Idea

**„Liebe geht durch die Haut."** — Selbstliebe schenken: dir oder ihr. Der eine Anlass, an dem Verschenken und Sich-selbst-Beschenken dieselbe schöne Geste sind. Rosen welken, Glow bleibt.

### Copy-Lead (wortgleich in Hero LP1, Mail 1/2, Meta-Angle A)

> **„Die längste Beziehung deines Lebens führst du mit deiner Haut. Zeit, sie zu feiern."**

### Die drei Narrative-Ebenen (Flash-Sale-adaptiert)

Als **Flash Sale** (`sale.typ: flash`) tragen Urgency + Anlass, nicht ein Saisonhook. Die Narrative sind Rahmen — kein Motiv-System wie beim Themen-Sale (Playbook 0.5).

1. **Emotional (Ich-Du-Rahmen):** Der Valentinstag als Anlass für **die längste Beziehung**, die du hast — die zu deiner Haut. Verliebt, warm, kein Kitsch. Rosé & tiefes Rot, Seidenband, Wachssiegel, Kerzenlicht — als Design-Layer, nicht als ganzes Motiv-Universum.
2. **Problem (der ehrliche Grund, JETZT zu handeln):** **Zeit ist der stille Feind deines Kollagens.** Ab Mitte 20 baut der Körper täglich ab; Stress und Schlafmangel beschleunigen das. Der Sale ist der 5-Tage-Anlass, endlich einzusteigen oder aufzustocken. `FLAG:STUDIE` — Zeit/Kollagen-Aussage mit Studie belegen bzw. Claim-konform formulieren.
3. **Offer (die drei stillen Feinde vs. die eine Antwort):** **25 % auf ALLES · MOV nur 30 €** — die niedrigste Einstiegsschwelle des Jahres. Für dich (Original, Plus, Intensiv, Augenpads) oder als Geschenk-Set „Für sie"/„Für dich".

### Hook-Bibliothek (für alle Assets — Kern-Hook wortgleich überall)

- Kampagnen-Dach: **„Liebe geht durch die Haut."**
- Kern-Hook (Playbook 3.5 „wortgleich"): **„Die längste Beziehung deines Lebens führst du mit deiner Haut."**
- Problem-Hook: **„Zeit ist der stille Feind deines Kollagens."**
- Feind 1: **Zeit** (biologischer Kollagen-Abbau ab Mitte 20)
- Feind 2: **Stress** (Cortisol beschleunigt den Abbau)
- Feind 3: **Schlafmangel** (nachts arbeitet die Regeneration am stärksten)
- Bundle-Hook „Für sie": **„Rosen welken. Dein Geschenk hält."**
- Bundle-Hook „Für dich": **„Sich selbst zu beschenken ist keine Ausrede. Es ist ein Anfang."**
- Finale (ab 14.2.): **„Zum Valentinstag gehört eine Überraschung. Diese liegt ab 69 € gratis dabei."**
- Last-Call: **„Der Countdown läuft ehrlich — bis heute 23:59, dann ist Schluss."**

`FLAG:STUDIE` — für „Zeit ist der stille Feind" und „ab Mitte 20 baut der Körper täglich ab" belastbare Belege einholen bzw. Formulierung an EU-Claims anpassen (Playbook 3.3 Zweischicht-Prinzip).

---

## 3 · Copy-Guardrails (Pflicht für jedes Asset)

Vollständig übernommen aus **Playbook Abschnitt 3** (Rafaels 10 Regeln + Flag-System + Zweischicht-Claims + Testimonial-Regel + 3-Ebenen-Ausnahme-Regel). Kampagnen-spezifische Ergänzungen:

- **Keine Klischees:** kein Herzchen-Emoji-Spam, keine „Prinzessin"-Copy, kein Rosen-Kitsch. Rosé/Rot als Farb-Layer + Wachssiegel/Seidenband als Deko-Elemente — souverän, warm, glow25-Ton.
- **Beide Perspektiven gleichwertig:** „für dich ODER für sie" — Selbstliebe nicht kleiner als Beziehungsliebe erzählen. Copy-Lead („die längste Beziehung") rahmt beides.
- **Kern-Hook wortgleich (Playbook 3.5):** „Die längste Beziehung deines Lebens führst du mit deiner Haut." — vor Übergabe grep-Check über alle Dateien.
- **Flash-Sale-Countdown-Disziplin (Playbook 0.5):** Countdown maximal prominent (Announcement-Bar + große Countdown-Fläche früh auf jeder Seite). Nie Reset, nie Evergreen-Fake — endet echt am 15.2., 23:59.

---

## 4 · Sale-Dramaturgie (Playbook Abschnitt 4 + 5 + 8 · flash-Sale-Zuschnitt)

### 4.1 Ehrliche Sale-Begründung

Kein Fake-Anlass, kein Lager-Drama. Der Valentinstag ist der Anlass, an dem Selbstliebe und Fremdliebe zusammenfallen — **einmal im Jahr, 5 Tage lang.** Zusatz-Begründung fürs Finale: die Valentins-Überraschung ist real limitiert (`FLAG:ZAHL` Stückzahl).

### 4.2 Preis-Anker, Streichpreise & Staffeln

- **Preis-Dreiklang überall** (Playbook 4.3): Streich → Sale → „Du sparst X %"
- **Grundpreis-Zeile je Größe:** Sale-Preis ÷ Füllmenge in kg, kaufmännisch (Playbook 4.2). Beispiele: Kollagen Plus 450 g → 29,99 € / 450 g → **66,64 € / kg**; Kollagen Original 450 g → 22,49 € / 450 g → **49,98 € / kg**
- **Staffeln (Playbook 4.1):** 1er = Normalpreis −25 % via Code; 3er = Festpreis −30 %; 6er = Festpreis −35 %. Vollständige Preistabelle: `docs/site-map.md` §7.
- **Bundles als Perceived-Value-Held:** „Für sie" 74,98 € → **56,24 €** (Ersparnis 18,74 €); „Für dich" 64,98 € → **48,74 €** (Ersparnis 16,24 €). Beide `fixed:true` im CATALOG, vom Code ausgenommen, zählen zu MOV/GWP.

### 4.3 GWP als Bonus-Stack — mit Reveal-Disziplin

- **Valentins-Überraschung ist ein Geschenk mit ausgewiesenem Wert** (Playbook 5.1) — `FLAG:ZAHL` da `wert_eur: 0` in Spec.
- **Reveal am 14.2. um 08:00** (Mail 5 GWP-Reveal) — vorher NIRGENDS: keine Mail, kein Social, kein Ad, kein Bild-Leak, kein Ungegated-Content.
- **Schwelle 69 € nach Rabatt** in DE/AT/CH.
- **Ehrliche Verknappungs-Copy** (Playbook 5.1): „real limitiert — gut X Stück, wenn weg, dann weg" — `FLAG:ZAHL` Stückzahl von Rafael.

### 4.4 Ehrliche Urgency (Flash-Sale = Urgency-Held)

- **Countdown ist der Held jeder Fläche** (Playbook 0.5 Flash): Announcement-Bar + eigene große Countdown-Sektion auf LP1/Homepage/PLP/PDP.
- **Dreifach-Scarcity ehrlich stapeln:** Zeit (Deadline 15.2., 23:59) + Bestand (Valentins-Überraschung real limitiert) + Anlass (Valentinstag = einmal im Jahr).
- **Nie-Reset-Versprechen** wörtlich in Copy: „startet nicht heimlich neu · keine Verlängerung".

### 4.5 Risk Reversal

- Garantie-Staffel nach Paketgröße (Playbook 10.5): `FLAG:LEGAL` — Rafael prüft aktuelle glow25-Konditionen; Muster 60 / 90 / 180 Tage (1/3/6 Monate).
- „Die Valentins-Überraschung behältst du in jedem Fall" — `FLAG:LEGAL` (GWP bei Retoure).

### 4.6 Stock-up-Logik (AOV-Hebel)

Selbstliebe = Routine = Bevorratung. Die 6er-Kachel als **„Vorrat"** (Playbook nutzt normalerweise Saison-Vorrat-Framing; im Flash-Sale ohne Saison → nüchternes „Vorrat"-Label). Savings-Math: 6 × 39,99 € = 239,94 € vs. 6er = 155,96 € → 83,98 € gespart.

### 4.7 Objection Handling, FAQ & letzter CTA (Playbook 2.6 Sektion 11 + 13)

- FAQ-Kern (12 Fragen): Code, Abo, Bundle, MOV, GWP-Reveal-Disziplin, Rückgabe, Wirkzeit, Verzehrempfehlung, Versand DE/AT/CH.
- Weggabelungs-Close mit CTA in Ich-Form: **„Ja, ich will meine Haut feiern"** — bewusster Selbstbezug, kein „…meinen Partner beschenken"-Push.

---

## 5 · Copy-Direction pro Asset

Vollständige Vorlagen: Playbook Abschnitt 2 (Seitentyp-Regeln) + Abschnitt 8 (E-Mail-/Channel-Dramaturgie). Kampagnen-spezifische Adaptionen:

### 5.1 Homepage-Sale-Layer

Kampagnen-Hero: Kicker `💝 Valentinstags Glow Sale · 11.–15. Februar · Code LOVE25`, H1 = **„Liebe geht durch die Haut."**, Lead = Copy-Lead-Satz, `.badge-25`-Signet („−25 % / auf alles"). Zickzack mit Kollagen Intensiv als Hero-Produkt-Block; Bundle „Für sie" prominent in Feature-Sektion.

### 5.2 Sale-PLP (Collection)

Hero mit `hero-deadline`-Pill („Endet am Mo 15.2., 23:59 Uhr"). Reihenfolge: **Featured Bundle „Für sie"** oben → Kollagen Intensiv → Kollagen Plus → Kollagen Original → Augenpads → Geschenk-Set „Für dich".

### 5.3 PDP (Master + Klone)

- `pdp.html` = Master (Kollagen Plus)
- `pdp-intensiv.html` = **Hero-PDP** (Playbook: hero_angebot Produkt = eigener Feature-Block)
- `pdp-original.html` = Kollagen Original
- `pdp-augenpads.html` = Augenpads

### 5.4 Cart mit GWP-Progress-Tracker

Meilensteine: 30 € MOV → 25 % + 69 € GWP-Schwelle → Valentins-Überraschung. Reveal-Disziplin: vor 14.2. 00:00 tragen ALLE Erwähnungen `gwp-gated` + `gwp-timebar` „🔒 Interne Notiz: zeitgesteuert — live erst im Finale (14.–15.2.)".

### 5.5 Announcement-Bar (Flash-typisch: Countdown maximal prominent)

- **Hauptphase (11.–13.2.):** `💝 Valentinstags Glow Sale: 25 % auf ALLES mit Code LOVE25 — endet in [HH:MM:SS]`
- **Finale (14.–15.2., ab 00:01):** `⏳ Finale: 25 % + gratis Valentins-Überraschung ab 69 € — endet in [HH:MM:SS]`

### 5.6 CRM-Mail-Sequenz (6 Mails: T-1 Tease + 5 Sale-Tage)

Playbook 8.1 auf 5-Tage-Sale gestaucht. `(X/5)`-Betreff-Zähler auf allen Offer-Mails.

| # | Tag | Wochentag | Job | Zeit | Betreff-Skizze |
|---|---|---|---|---|---|
| 1 | T−1 (10.2.) | Mi | **Tease** | 18:00 | „Morgen: Ein Geständnis." (Preheader: „5 Tage Selbstliebe.") — **KEIN** Code, kein Prozent |
| 2 | Tag 1 (11.2.) | Do | **Launch** `(1/5)` | 08:00 | „25 % auf ALLES. Code LOVE25 · (1/5)" — Copy-Lead im Body, Hero-Bundle „Für sie" featuren |
| 3 | Tag 2 (12.2.) | Fr | **Story** `(2/5)` | 11:30 | „Deine längste Beziehung — und warum sie zählt · (2/5)" — Kern-Hook + Wirk-Timeline |
| 4 | Tag 3 (13.2.) | Sa | **Halbzeit** `(3/5)` | 09:00 | „Eine kleine Wochenend-Rechnung ☕ · (3/5)" — €/Tag, 6er-Vorrat-Math, Copy soft |
| 5 | Tag 4 (14.2.) | So (**Valentinstag**) | **GWP-Reveal + Regret** `(4/5)` | 08:00 | „Wir legen was drauf 🎁 · (4/5)" — Reveal Valentins-Überraschung, Regret-Frame |
| 6 | Tag 5 (15.2.) | Mo | **Final Hours** `(5/5)` | 18:30 | „Letzte Stunden · (5/5)" — kürzeste Mail: eine Headline, EIN CTA in Ich-Form |

**Zusatz-Mails (Playbook 8.1):**
- **Mail 1b (VIP-Early-Access):** Tease-Abend 10.2., 20:00 — an Top-Glowies mit `?vn={{Vorname}}&early=1`, VIPs aus Mail 1 unterdrücken
- **Plain-Text-Founder-Mail:** 14.2. (Sa) morgens 07:00 — persönlich von Rafael, ohne Template, EIN nackter Link auf `lp1.html#angebot`, teilt sich Zähler mit `(4/5)`
- **Post-Purchase-Trigger:** +30 Min nach jedem Kauf, Reaffirm + Stock-up-Link — vor 14.2. GWP-frei

**Reveal-Disziplin:** Mails 1–4 nennen die Valentins-Überraschung NICHT. Mail 5 startet Finale-Countdown und benennt Inhalt+Wert konkret (`FLAG:FAKTEN`).

### 5.7 Social-Posts (5, `kanaele.social_posts: 5`)

Playbook 8.2 auf 5 Posts gestaucht (Bogen: Tease → Launch → Mid → GWP → Final):

1. **Post 1 — Pre-Tease (9.2., Mo):** Motiv (Seidenband, Rosenblätter-Schatten), KEIN Produkt, kein Rabatt, kein Code · „Glocke aktivieren"-CTA + Story-Countdown-Sticker
2. **Post 2 — Launch (11.2., Do):** Offer komplett, Bundle „Für sie" featuren, Copy-Lead als erste Zeile
3. **Post 3 — Mid-Sale (12.2., Fr):** Mix & Match — dir oder ihr; UGC-Aufruf für den 14.2.
4. **Post 4 — GWP-Reveal (14.2., So, ab 08:00):** Valentins-Überraschung ab 69 € (Wert `FLAG:ZAHL`), Countdown-Sticker
5. **Post 5 — Final Hours (15.2., Mo):** Story-Serie, „endet ehrlich um 23:59", `#LiebeDurchDieHaut`

### 5.8 Paid Ads

- **Angle A (Offer-led):** Copy-Lead + LOVE25 · ab 11.2. läuft
- **Angle B (Problem-Hook):** „Zeit ist der stille Feind deines Kollagens" + Studienzahl (`FLAG:STUDIE`) → warm: Listicle; cold: LP2
- **Angle C (GWP-Finale):** „Nur noch 2 Tage: Valentins-Überraschung geschenkt" — **erst ab 14.2., 00:01 · vorher NIE ausspielen**
- UTM + Auto-Code-Mechanik (LOVE25 auto-applied); Käuferinnen der Hauptphase aus A/B raus, mit C zurückholen; Influencer-Audiences von 25 %-Ads ausgeschlossen

### 5.9 Care-Makros

`macros.html` (Playbook 8.5): (1) Code funktioniert nicht (LOVE25 · MOV 30 € · Abo/Bundle-Ausschluss · kein Stacking · Zeitraum 11.–15.2.), (2) GWP (Valentins-Überraschung fehlt / ausverkauft / was ist drin+Wert — `FLAG:FAKTEN` bis Reveal), (3) Bestellung & Versand, (4) Sortiment & Sale-Ende (kein Abo-Rabatt · warum Bundle ausgenommen · Verlängerung? → ehrlich Nein).

### 5.10 Influencer

- **30 %-Codes** (`NAME30`), auto-applied via Link
- **DACH-Briefing:** `briefings.html` — Timeline (Hauptphase 11.–13.2. vs. Finale 14.–15.2., Reveal-Disziplin gilt AUCH für Creator), Do's & Don'ts, Mindest-Deliverables (1 Reel · min. 2 Stories · Story-Countdown am 15.2.)
- **Personalisierte Shop-Seite:** `influencer-plp.html`-Muster

---

## 6 · Was du noch brauchst (gesammelte Flags — vor Übergabe abarbeiten)

**Rafael muss liefern (`FLAG:ZAHL` / `FLAG:FAKTEN`):**
- Valentins-Überraschung: **Wert (€)**, **Stückzahl je Markt**, **Inhalt** (was ist drin) — bis dahin Placeholder + Flag; Reveal-Mail 5 kann ohne diese drei Werte nicht final gehen
- Umsatz-Ziel, AOV-Ziel (`ziele.umsatz_eur = 0`, `ziele.aov_eur = 0`) → Rafael, `FLAG:ZAHL`

**`FLAG:STUDIE`:**
- Kern-Hook „Zeit ist der stille Feind deines Kollagens" — Studienzahl `{{STUDIEN_ZITAT}}` + Quelle einholen (Playbook 10.7)
- „Ab Mitte 20 baut der Körper täglich Kollagen ab" — Belegkette
- Wirk-Timeline (Tag 1 / Woche 4–8 / Monat 3 / Monat 6) — Claim-konform mit EFSA-Bausteinen (Playbook 3.3)

**`FLAG:LEGAL`:**
- Garantie-Staffel-Zeile (Playbook 10.5: `{{GARANTIE_STAFFEL}}` 60/90/180 Tage) — aktuelle glow25-Konditionen
- GWP bei Retoure: „behältst du in jedem Fall" nur nach Freigabe
- CH-Markt: CHF-Preise + Schwellen (aktuell 1:1 aus EUR übernommen, da Spec keine `preis_chf`/`schwellen_chf` liefert)

**`FLAG:FAKTEN`:**
- Grundpreis-Zeilen aus Live-PDPs verifizieren (Playbook 4.2)
- Kollagen Intensiv 75 g (30×2,5 g) Grundpreis-Formel: 37,49 € ÷ 0,075 kg = **499,87 € / kg** — plausibel (Portions-Format), aber gegen Live-PDP prüfen
- 225-g-Größen (Kollagen Plus & Original) in Spec ohne Preis (`normalpreis_eur: 0`, `im_sale: false`) — Playbook: nicht bauen, außer Rafael liefert Preis nach

**`FLAG:ECHTE STIMMEN` / `[ECHTE, VERIFIZIERTE STIMME NÖTIG]`:**
- Alle Testimonials sind als „(Beispiel)" gekennzeichnet — vor Launch durch verifizierte Kundinnen-Stimmen ersetzen (Homepage-Review-Wall 6, PLP 1, Cart 1, PDP 3, LP1 3+3)

**`FLAG:COPY`:**
- Hero-H1 auf Kollagen-Intensiv-PDP (Hero-Produkt) — final texten
- Bundle-Beschreibungen „Für sie" & „Für dich" — der Ich-Du-Rahmen soll überall gleichwertig sein

**`FLAG:ASSET`:**
- Rosé-/Rot-Kampagnen-Motive (Seidenband, Rosenblätter, Wachssiegel, Kerzenlicht) müssen generiert werden — glow25.de hat keine Valentinstags-Motive im CDN
- `assets/valentins-ueberraschung.png` — Packshot der Überraschung (**vor Reveal geheim halten**; nur intern gebriefed)
- `assets/geschenk-set-fuer-sie.jpg` & `assets/geschenk-set-fuer-dich.jpg` — Bundle-Renderings
- `assets/kollagen-intensiv-packshot.jpg` — vom Live-Shop-CDN (existiert im Referenz-Paket)
- Kampagnen-Video für LP1-Problem-Sektion (Zeit/Kollagen-Metapher) — GPT Image 2 + Kling 3.0 Turbo

**Spec-Widersprüche (bewusst so belassen, an Rafael melden):**
- `sale.typ: flash` + `kanaele.landingpage_long: true` → Long-LP wird gebaut (Rafael hat sie aktiviert), aber Flash-Regel „LP kann entfallen" ist damit überschrieben. Countdown-Prominenz aus Flash-Regel bleibt (Playbook 0.5)
- `Bundles` in `offer.ausschluesse` → Bundles vom Code ausgenommen, aber `hero_feature: true` bei „Für sie" → Bundle führt LP an (Playbook 4.8, Hero-Prioritäts-Regel)

---

*Erstellt aus `docs/sale-spec.json` (Wizard-Export) + Playbook 3.7.2026-Stand. Referenz-Muster: Summer-Glow-Sale (Juli 2026, `~/Desktop/Frenk/summer-glow-sale/`).*
