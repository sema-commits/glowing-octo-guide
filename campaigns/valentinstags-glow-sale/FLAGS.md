# FLAGS — Valentinstags Glow Sale · was du noch brauchst

> Aggregierte Sammel-Liste aus allen Assets (Playbook 3.2 „Nie entschärfen + Flag-System"). Vor Go-Live abarbeiten.
> Detailkontext & Verortung: `docs/campaign-brief.md` §6 · Regelwerk: `docs/sale-playbook.md`.

---

## 🚩 Priorität 1 — Sale-Blocker (ohne diese Werte kein Go-Live)

### FLAG:ZAHL — Rafael muss liefern

- [ ] **Valentins-Überraschung · Wert (€)** — Spec liefert `wert_eur: 0`. Playbook 5.1 verlangt die Formel „(Wert X €)" in JEDEM Vorkommen. Ohne Wert kann Mail 5 (Reveal), Cart-`gwp-card`, PDP-`gwp-hint`, Care-Makro und Ads Angle C nicht final gehen.
- [ ] **Valentins-Überraschung · Stückzahl** — Spec liefert `stueckzahl: null`. Playbook 5.1 verlangt echte Verknappungs-Copy „gut X, wenn weg, dann weg". NIE erfinden (Playbook 3.5).
- [ ] **Ziele** — `ziele.umsatz_eur: 0` und `ziele.aov_eur: 0` in Spec. Für interne Steuerung, Testing-Matrix und KPI-Kette in `emails.html`.

### FLAG:FAKTEN

- [ ] **Valentins-Überraschung · Inhalt** — Spec liefert `inhalt: ""`. Nötig für Reveal-Mail, Cart-Goodie-Karte, `macros.html` Block 2.
- [ ] **Kollagen Intensiv Grundpreis (75 g Portions-Format)** — Rechenformel liefert 499,87 €/kg. Gegen Live-PDP verifizieren.
- [ ] **225-g-Größen (Kollagen Plus, Kollagen Original)** — In Spec ohne Preis (`normalpreis_eur: 0, im_sale: false`). Playbook: nicht bauen. Rafael entscheidet, ob eine 225-g-Zeile auf die PDPs soll (dann Preis nachliefern).
- [ ] **MwSt.-Satz DE/AT/CH** — Legal-Zeile auf jeder Kaufbox/Kachel (aktuell „7 % MwSt." aus Referenz).

---

## 🚩 Priorität 2 — Compliance & Rechtliches

### FLAG:STUDIE

- [ ] **Kern-Hook „Zeit ist der stille Feind deines Kollagens"** — belastbare Studie beschaffen bzw. Formulierung claim-konform anpassen (Playbook 3.3 Zweischicht-Prinzip). Vorkommen: LP1 Problem-Sektion, Homepage-Hook, PLP-Banner, Ads Angle B, `listicle.html` Grund 1, Story-Mail — vor Übergabe grep-Check auf wortgleiche Verwendung (Playbook 10.7).
- [ ] **„Ab Mitte 20 baut der Körper täglich Kollagen ab"** — Belegkette einholen.
- [ ] **Wirk-Timeline** (Tag 1 / Woche 4–8 / Monat 3 / Monat 6) — Claim-konform mit EFSA-Bausteinen; jede Stufe braucht wörtlichen Health-Claim mit `*`-Fußnote (Playbook 3.3).
- [ ] **`{{STUDIEN_ZITAT}}` + `{{STUDIEN_QUELLE}}`** — Zahl nach der Formel „Behauptung → Beweis → Übersetzung"; hochgestellte ¹, nummerierte Quellen-Fußnote am Sektionsende.

### FLAG:LEGAL

- [ ] **Garantie-Staffelung** (Playbook 10.5): 60/90/180 Tage-Muster aus Referenz — aktuelle glow25-Konditionen freigeben. Bei Freigabe: alle pauschalen Garantie-Nennungen im Paket angleichen (grep auf den alten Wert).
- [ ] **GWP bei Retoure** — „Die Valentins-Überraschung behältst du in jedem Fall" darf erst nach Freigabe stehen.
- [ ] **CH-Markt · CHF-Preise & Schwellen** — Spec liefert weder `preis_chf` noch `schwellen_chf`; aktuell übernehmen wir 1:1 aus EUR (Playbook 5.1). Rafael prüft gegen den aktuellen CH-Shop.
- [ ] **Verlängerungs-Wording** — „Nie-Reset"-Formulierungen der Hauptphase (LP1 Sektion 12) sind Copy — bei Verlängerungs-Entscheidung `FLAG:LEGAL` an der Countdown-Copy.

---

## 🎨 Priorität 3 — Assets zu produzieren

### FLAG:ASSET

- [ ] **Hero-Motive Valentinstags-Look** (glow25.de hat keine Valentinstags-Motive im CDN):
  - `assets/valentins-hero-desktop.jpg` — Homepage-Hero, LP1-Hero, OG-Image
  - `assets/geschenk-set-fuer-sie.jpg` — Bundle-Hero-Kachel, PLP-Featured, Mail 2
  - `assets/geschenk-set-fuer-dich.jpg` — Bundle-Tile
  - `assets/valentins-briefumschlag.jpg` — Motiv-Element (Wachssiegel + Seidenband)
  - Prompt-Formel: „Photorealistic beauty editorial, romantic candlelit love-letter mood, soft rosé & deep red palette (#b04658 accents), silk ribbon, rose petals on cream linen, handwritten letter with red wax seal, unbranded collagen product with label turned away, editorial premium photography, no text no logos"
- [ ] **Kampagnen-Video Problem-Sektion** (Kern-Hook „Zeit"):
  - `assets/zeit-kollagen-video.mp4` + `assets/zeit-kollagen-poster.jpg`
  - Rezept: GPT-Image-2-Keyframes (Kerze angezündet → halb niedergebrannt) + Kling 3.0 Turbo (Zeitraffer 6–8 Sek.)
- [ ] **Rosenblätter-Streubild** `assets/rosenblaetter-scatter.svg` — für `.petal-scatter`-Klasse im Design-Kit
- [ ] **Valentins-Überraschungs-Packshot** `assets/valentins-ueberraschung.png` — **NICHT vor 14.2. auf Server pushen** (Reveal-Disziplin Playbook 5.4). Bis dahin `photo-tile` mit `data-prompt` als Platzhalter.

---

## ✍️ Priorität 4 — Copy-Redaktion & Struktur-Anpassung

### FLAG:COPY

- [ ] **`emails.html` von 8 auf 6 Mails komprimieren** (Playbook 8.1 · Sale-Dauer + Tease):
  - Ist-Zustand: 8 Mails aus dem Summer-Glow-Muster (7-Tage-Sale)
  - Soll-Zustand für 5-Tage-Flash: T−1 Tease (10.2. 18:00) + 5 Sale-Tag-Mails (Launch/Story/Halbzeit/GWP-Reveal+Regret/Final Hours)
  - Zusatz-Mails bleiben: VIP-Mail 1b, Founder-Plain-Text (14.2. morgens), Post-Purchase-Trigger
  - Betreff-Zähler: `(1/5)`–`(5/5)` — bereits gesetzt bis (5/5), ab (6/7) mit `(FLAG: über 5)` markiert
  - Details: `docs/campaign-brief.md` §5.6
- [ ] **`social.html` von 7 auf 5 Posts kürzen** (Spec: `social_posts: 5`):
  - Ist-Zustand: 7 Post-Karten
  - Soll-Zustand: 5 Posts nach Bogen Pre-Tease → Launch → Mid → GWP-Reveal → Final Hours
  - Details: `docs/campaign-brief.md` §5.7
- [ ] **Kern-Hook wortgleich prüfen** — „Die längste Beziehung deines Lebens führst du mit deiner Haut." auf: Homepage-Hero, PLP-Banner, LP1-Hero, Mail 1/2 Body, Meta-Ad Angle A Primary. Grep-Check vor Übergabe.
- [ ] **Motto „Liebe geht durch die Haut"** überall gleich — Kampagnen-Dach.
- [ ] **Bundle-Beschreibungen „Für sie" & „Für dich"** — Ich-Du-Rahmen gleichwertig; keine Copy, die „Für dich" als zweite Wahl framet.
- [ ] **Hero-H1 auf `pdp-intensiv.html`** — final texten (Hero-Produkt, `hero_angebot: true`).
- [ ] **`influencer-plp.html`** — Platzhalter-Vorname `<Name>` durch Real-Wert ersetzen bei jedem Creator-Rollout.

---

## 💬 Priorität 5 — Testimonials

### FLAG:ECHTE STIMMEN / [ECHTE, VERIFIZIERTE STIMME NÖTIG]

Alle Testimonials sind derzeit `(Beispiel)` gekennzeichnet. Vor Launch durch verifizierte Kundinnen-Stimmen ersetzen (Playbook 3.4):

- [ ] **Homepage-Review-Wall** — 6 Karten inkl. mind. 1 Sale-Einwand („25 % auf alles klingt zu schön, um wahr zu sein")
- [ ] **PLP** — 1 Testimonial
- [ ] **Cart** — 1 Testimonial (bei den Items)
- [ ] **PDP (jede)** — 3 Testimonials
- [ ] **LP1** — 3 Regret + 3 Einwand = 6 Testimonials

**Testimonial-Regel (Playbook 3.4):**
- Headline = wörtlicher Kunden-Einwand in typografischen Anführungszeichen
- Schlüssel-Aussagen `<strong>`
- Absender: „Vorname N., Alter" + „Verifizierte Kundin · (Beispiel)"
- Wirk-Aussagen mit nummerierten Sternchen (*¹ *² *³) + `.review-claims`-Fußnote (jede Nummer → Claim + Nährstoff + Produkt)

---

## ⚙️ Priorität 6 — Technik-Checks vor Go-Live

### Live-Gang-Checkliste (Playbook 5.5)

- [ ] `grep -rn "GWP_DEMO" *.html` — ALLE Vorkommen auf `false` setzen (lp1.html hat ZWEI: Zeitsteuerungs-Script + Cart-Script)
- [ ] Deadline-ISO byte-identisch in allen Scripts: `grep -h "T23:59" *.html | sort -u` → genau ein Wert (`2027-02-15T23:59:59+01:00`)
- [ ] Simulation Phase 1 (Systemzeit vor 14.2. 00:00): keine `.gwp-gated`-Reste im DOM, `.gwp-alt`-Texte sichtbar
- [ ] Simulation Finale (Systemzeit im 14.–15.2.-Fenster): GWP-Sektionen da, Drawer-Skala bis 69 €, Geschenk-Zeile erscheint ab Schwelle
- [ ] Keine `.gwp-timebar` / `demo-note` mehr sichtbar (live)
- [ ] Kein Goodie-Leak in Mails 1–4, Social 1–3, Ads Angles A/B, OG-Images, Bild-Assets
- [ ] Live-Social-Proof von Demo-Simulation auf echte Order-Events umgestellt (oder Sektion entfernt)

### Preis-Simulation (Playbook 9)

Warenkorb-Fälle rechnen (jeder muss stimmen):
- [ ] Unter MOV (< 30 € vor Rabatt) → Code NICHT aktiv, keine GWP-Anzeige
- [ ] Über MOV, unter GWP-Schwelle (30–69 € nach Rabatt) → 25 % Code aktiv, GWP-Fortschritt aber nicht erreicht
- [ ] Fixed-only (nur Bundle „Für sie") → kein Code-Rabatt (Bundle ausgenommen), Bundle-Ersparnis im „Du sparst heute"
- [ ] Mix (Bundle + Einzelprodukt) → nur der nicht-fixed-Anteil bekommt 25 %-Code; Bundle-Anker separat als Ersparnis
- [ ] Über GWP-Schwelle (≥ 69 € nach Rabatt) im Finale-Fenster → Valentins-Überraschung wird automatisch dazugelegt
- [ ] Über GWP-Schwelle in Phase 1 (vor 14.2.) → KEINE Überraschung sichtbar/gerechnet

### Grep-Checks (Copy-Compliance)

- [ ] `grep -rn "bereits eingepreist" *.html` → 0 Vorkommen in Kunden-Copy (Rafaels Regel 5). Erlaubt sind „Schon fertig gerechnet", „−X % schon im Preis", „mehr Rabatt, als der Code geben würde".
- [ ] `grep -rn "Dose\|Dosen" *.html` → 0 Vorkommen (Rafaels Regel 3: „Pakete/Packungen" statt „Dosen")
- [ ] `grep -rn "font-serif" *.html` → nur Verwendung in `.logo`-Klasse (Playbook 6.2)
- [ ] `grep -rn "SUMMER25\|Summer Glow\|Beauty Bag\|beauty-bag" *.html` → 0 Vorkommen
- [ ] `grep -rn "b00023\|fbe7e7" *.html` → 0 Vorkommen (alte Sale-Farbe)
- [ ] `grep -rn "Sommer\|Juli\|UV\|Chlor\|Salzwasser\|Sonne" *.html` → 0 Vorkommen (Summer-Glow-Motiv)

---

## 📋 Meta — Spec-Auffälligkeiten (nicht Blocker, aber flag-wert)

- [ ] **`sale.typ: "flash"` + `kanaele.landingpage_long: true`** — Playbook 0.5 sagt für Flash-Sale: „LP kann entfallen". Rafael hat sie explizit aktiviert (Wizard-Auswahl); die LP wird gebaut, aber Flash-Regel „Countdown maximal prominent" bleibt (siehe `docs/design-kit.md` §2).
- [ ] **`Bundles` in `offer.ausschluesse`** — Bundles vom Code ausgenommen (`fixed:true`); Bundle „Für sie" mit `hero_feature: true` führt LP-Bestseller-Block trotzdem an (Playbook 4.8).
- [ ] **`influencer.aktiv: true` + `kanaele.influencer_briefings: true`** — konsistent, keine Rückfrage.
- [ ] **`maerkte.laender: ["DE", "AT", "CH"]` + `maerkte.sprachen: ["de"]`** — Demo-Paket entsteht auf Deutsch (Rafaels Regel 4); weitere Sprachen als TODO in `briefings.html` markt-spezifische Kapitel.

---

*Aggregiert aus allen 22 Asset-Dateien + Docs. Nach jeder Iteration erneut generieren: `grep -rn "FLAG:" *.html docs/*.md`.*
