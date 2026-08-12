# Valentinstags Glow Sale — Design-Kit (verbindlich für ALLE Seiten)

> Ableitung aus dem Summer-Glow-Design-Kit (Playbook 6.2 „Marken-invariant") + Kampagnen-spezifische Sale-Tokens.
> **Sale-Typ `flash` (Playbook 0.5):** kein voll ausgebautes Motiv-System — Rosé/Rot ist Farb-Layer, Wachssiegel/Seidenband/Rosenblätter sind Deko-Elemente. Countdown ist der visuelle Held jeder Fläche.

---

## 1. Der `:root`-Token-Block (in JEDE Seite unverändert kopieren)

Nur die zwei Sale-Tokens (`--sale`, `--sale-tint`) sind kampagnen-spezifisch — der Rest bleibt Brand-invariant (Playbook 6.2).

```css
:root{
  /* Marke & Text — invariant */
  --brand:#4b3334; --brand-hover:#180001; --muted:#817071; --coffee-400:#726766;
  --gold:#c9b389; --gold-light:#ebd8b2; --star:#c9b389;

  /* Flächen — invariant */
  --cream:#fdfbf7; --cream-2:#faf7f0; --cream-3:#f9f3e9; --cream-4:#e9e0d1; --paper:#fffefd;

  /* Akzente — invariant */
  --orange:#BE6330; --orange-dark:#AB5426; --orange-darker:#8f4520;
  --orange-light:#C0774A; --orange-tint:#f8efe6;
  --blue:#2C4B8E;

  /* Status — invariant */
  --success:#21a050; --success-tint:#e7f5ec; --success-border:#b8e2c6;

  /* SALE — KAMPAGNEN-SPEZIFISCH (Valentinstags Glow) */
  --sale:#b04658;       /* Rosé-Rot · warm, verliebt, souverän */
  --sale-tint:#fbebed;  /* Sanftes Rosé — Du-sparst-Pills, Codebox-Grund, GWP-Rahmen */

  /* Fonts — PFLICHT-Setup (Kein-Serif-Headlines-Regel · Playbook 6.2) */
  --font-head:'Jost',system-ui,sans-serif;
  --font-body:'Jost',system-ui,sans-serif;
  --font-serif:'Playfair Display',Georgia,serif;  /* NUR fürs Logo-Wortmark */

  /* Geometrie — invariant */
  --r:6px; --r-form:10px;
  --maxw:680px; --wide:1140px; --btn-h:52px;

  /* Abstands-Skala — invariant */
  --sp-2:8px; --sp-4:16px; --sp-6:24px; --sp-8:32px;
  --sp-12:48px; --sp-16:64px; --sp-24:96px;
}
```

**Farbwahl-Begründung:**
- **`--sale: #b04658`** — Rosé mit tiefem Rot-Anteil (kein Kirsch-Rot, kein Kitsch-Pink). Kontraststark auf Creme, warm auf Weiß. Signalisiert Valentinstag ohne zu schreien. Der Wert stammt aus der Spec (`sale.theme.akzent_farbe`).
- **`--sale-tint: #fbebed`** — sanftes, aus `--sale` abgeleitetes Rosé (Lightness ~94 %). Trägt Du-sparst-Pills, Codebox-Grund und GWP-Rahmen ruhig, ohne den warmen Cream-Grund zu überstrahlen.

---

## 2. Sale-Layer im Flash-Sale-Zuschnitt (Playbook 0.5)

Was **entfällt** ggü. Themen-Sale:
- **Kein Motiv-System** (Playbook 6.1 `{{KAMPAGNEN_MOTIV}}`) — keine Postkarten/Briefmarken/Koffer-Klassen, keine `bg-love-hero`/`-sunset`/`-sale`-Verläufe als voll ausgebautes Stimmungs-Universum
- **Keine Caption-Tonalität** als Content-System
- **Kein Saison-Hook** (`{{KERN_HOOK}}`/`{{FEIND_1..3}}` bleiben aber inhaltlich — Zeit/Stress/Schlafmangel — sind aber Copy, nicht Design-Element)

Was **maximal prominent** wird:
- **Announcement-Bar mit Countdown** (Höhe & Kontrast überprüfen — Playbook 0.5 „Countdown maximal prominent")
- **Große Countdown-Fläche** auf Homepage-Hero, LP1-Hero, PLP-Hero (statt Motiv-Collage): zentral, `.badge-25`-Signet + 4-Einheiten-Timer
- **`.badge-25`-Signet in `--sale`-Rosé** — als kampagnen-übergreifendes visuelles Zeichen

Was **als reduzierter Deko-Layer** dazukommt (nicht als Motiv-System, sondern als Akzent):
- **Wachssiegel-Kante** (`.stamp`, aus Summer Glow übernommen) — statt Briefmarken-Kante, im Zusammenhang mit dem Sale-Rot
- **Seidenband-Grafik** — optionaler dekorativer Rand für den `.badge-25` und Bundle-Karten
- **Rosenblätter-Schatten** — dezent, im Hero-Hintergrund (SVG-Streubild), maximal 12 % Deckkraft

---

## 3. Marken-invariante Regeln (Playbook 6.2)

Diese Regeln stehen über allem — NIE anfassen:

1. **Fonts:** Headlines & UI immer **Jost** (Sans); **Serif (Playfair) NUR fürs Logo-Wortmark** via `--font-serif`. Keine Serif-Headlines, nirgends.
2. **Sale-UI-Farbdisziplin:** ALLE Sale-Elemente (Badges, Sale-Preise, Countdown-Bar, Cart-Count, GWP-Rahmen, Nav-Sale-Link) referenzieren ausschließlich `--sale`/`--sale-tint`. Brand-Palette (Marken-/Cream-/Orange-Töne) bleibt für Story & Stimmung unangetastet.
3. **Abstände nur über die `--sp`-Skala.** Sektionen `--sp-24` (mobil `--sp-16`), Gruppen `--sp-4`, Trennungen `--sp-8`.
4. **Nav/Footer-Kanon** (`docs/nav-footer-kanon.md`) byte-identisch übernehmen.
5. **Alle `:root`-Tokens identisch auf jeder Kampagnen-Seite** (ein Block, kopiert).

---

## 4. Kampagnen-spezifische Deko-Klassen (dünn — Flash-Zuschnitt)

### 4.1 Wachssiegel-Stempel (`.stamp` — aus Summer Glow übernommen)

```css
.stamp{--stamp-bg:#fff; position:relative; display:inline-block; background:var(--stamp-bg);
  padding:14px;
  -webkit-mask:radial-gradient(circle 5px, transparent 98%, #000) -5px -5px / 10px 10px;
          mask:radial-gradient(circle 5px, transparent 98%, #000) -5px -5px / 10px 10px;
  filter:drop-shadow(0 6px 16px rgba(75,51,52,.16))}
.stamp--wax{--stamp-bg:var(--sale-tint); border:1px dashed var(--sale)}
```

### 4.2 Seidenband-Streifen (`.silk-ribbon` — dezenter Hintergrund-Akzent)

Optional, nur für Bundle-Feature-Karten und Hero-Signet-Umgebung:

```css
.silk-ribbon{
  background:linear-gradient(180deg, var(--sale) 0%, var(--sale-tint) 100%);
  height:6px; border-radius:100px; opacity:.85
}
```

### 4.3 Rosenblätter-Streubild (SVG als Hintergrund-Layer, `.petal-scatter`)

Als dezentes Muster im Hero-Hintergrund (max 12 % Deckkraft) — nur wenn ein Bild fehlt:

```css
.petal-scatter{background-image:url("assets/rosenblaetter-scatter.svg");
  background-size:800px; background-repeat:repeat; opacity:.12}
```

`FLAG:ASSET` — `assets/rosenblaetter-scatter.svg` muss generiert werden (GPT Image 2 mit Vektorisierung, oder Illustration).

### 4.4 25 %-Signet (`.badge-25` — aus Summer Glow, in `--sale`-Rosé)

Farbe kommt automatisch aus dem Token. Kein Klassen-Umbau nötig.

```html
<div class="badge-25"><b>−25 %</b><span>auf alles</span></div>
```

Regel: immer `-8deg` Rotation, immer `--sale`-Rosé, nie Orange/Gold, Text immer `−25 %` + `auf alles` (Influencer-PLP: `−30 %`).

---

## 5. Verbindliche Checkliste (Playbook 6.2 + Design-Kit)

1. **Nur Tokens.** Farben und Fonts NIE hart kodieren.
2. **Kein Serif in Headlines.**
3. **Zickzack-Regel** in LP1: Bildseiten strikt alternierend.
4. **Produktfotos immer `object-fit:contain`** (+ Innenabstand).
5. **Abstände nur über `--sp-*`.**
6. **Jede Seite self-contained:** eine HTML-Datei mit `<style>` und `<script>` inline.
7. **Announcement-Bar + Header identisch auf allen Seiten:** exakt gleiches Markup, gleicher `localStorage`-Key `love_glow_cd_deadline`. Reihenfolge im `body`: Countdown-Bar → `.topbar` → Inhalt → Footer → `.sticky-cta` → Scripts.
8. **Sale-Anker kontrasthart:** Rabatt-Kommunikation immer in `--sale`/`--sale-tint`.
9. **Copy nie eigenmächtig abschwächen** — stärkste Formulierung; Heikles als HTML-Kommentar flaggen.
10. **Kampagnen-Fakten** aus `docs/sale-spec.json` & `docs/site-map.md` — nie Zahlen erfinden.

---

*Erstellt aus `docs/sale-spec.json`; Struktur folgt Summer-Glow-Design-Kit; für Flash-Sale schlank gehalten.*
