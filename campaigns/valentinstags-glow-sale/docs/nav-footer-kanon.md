# Nav & Footer — KANON (Valentinstags Glow Sale)

> **Verbindlich für ALLE Seiten des Demo-Pakets.** Die drei Blöcke unten (CSS, Topbar-HTML, Footer-HTML) werden **UNVERÄNDERT** per Copy-Paste übernommen — kein Umbenennen, kein Kürzen, keine „Verbesserungen". Referenz-Implementierung: `homepage.html`.
> Vorbild: echte glow25.de-Navigation & Footer (`docs/site-structure.md` §1 + §2), im bestehenden einfachen Topbar/Footer-Stil des Demo-Pakets. Die Mega-Nav ist eine **reine CSS-Lösung** (`:hover` + `:focus-within`) — **kein JS nötig**.

---

## Voraussetzungen (auf jeder Zielseite bereits vorhanden, Design-Kit §1–2)

1. Der `:root`-Token-Block aus `docs/design-kit.md` §1.
2. `.topbar{position:sticky; …}` + `.topbar .wrap{…; height:56px}` + `.logo`-Styles (Basis-Skelett). Das Megamenü positioniert sich absolut **relativ zur sticky `.topbar`** — ohne `position:sticky` auf `.topbar` hängt das Panel falsch.
3. `.btn`-Klasse (für den Newsletter-Button im Footer).
4. Countdown-Bar oben (byte-gleich wie `homepage.html`, fixe Deadline `2027-02-15T23:59:59+01:00`) und der Seiten-eigene Fit-Script, der `.topbar` unter die Countdown-Bar setzt — beides bleibt unangetastet.

---

## (a) CSS-Block — ans **ENDE** des `<style>`-Blocks einfügen

Nur Tokens; einzige Roh-Werte sind `#fff`/`rgba(…)` in Schatten (erlaubt lt. Design-Kit §5.1). Alte, seitenlokale `.nav`/`.topnav`/`.cart-link`/Footer-Regeln dürfen stehen bleiben — dieser Block steht am Ende und gewinnt.

```css
/* ============================================================
   KANON: Topbar-Nav (Megamenü) + Footer — Valentinstags Glow Sale
   Quelle: docs/nav-footer-kanon.md — UNVERÄNDERT übernehmen!
   ============================================================ */

/* --- Topnav-Basis --- */
.topnav{display:flex; align-items:center; gap:26px}
.topnav>a, .topnav .nav-link{font-family:var(--font-body); font-size:.95rem; font-weight:600;
  color:var(--brand); text-decoration:none; letter-spacing:.02em; text-transform:none}
.topnav>a:hover, .topnav .nav-link:hover{color:var(--orange-dark)}
.topnav .cart{position:relative; display:inline-flex; align-items:center; font-size:1.35rem; line-height:1}
.topnav .cart .cart-count{position:absolute; top:-7px; right:-11px; background:var(--sale); color:#fff;
  font-size:.62rem; font-weight:700; min-width:17px; height:17px; border-radius:100px;
  display:flex; align-items:center; justify-content:center; padding:0 4px}

/* --- Megamenü „Unsere Produkte" (reines CSS: :hover + :focus-within, kein JS) --- */
.nav-item--mega{display:flex; align-items:center; height:56px}
.nav-caret{font-size:.7em; margin-left:4px; color:var(--muted)}
.mega{position:absolute; left:0; right:0; top:calc(100% - 1px); z-index:55; background:var(--paper);
  border-bottom:1px solid var(--cream-4); box-shadow:0 26px 50px rgba(75,51,52,.16);
  opacity:0; visibility:hidden; transform:translateY(8px); pointer-events:none;
  transition:opacity .18s ease, transform .18s ease, visibility 0s linear .18s}
.nav-item--mega:hover .mega, .nav-item--mega:focus-within .mega{
  opacity:1; visibility:visible; transform:none; pointer-events:auto; transition-delay:0s}
.mega-inner{max-width:var(--wide); margin:0 auto; padding:var(--sp-6) 28px;
  display:grid; grid-template-columns:repeat(4,1fr); gap:var(--sp-4)}
.mega-card{position:relative; display:flex; flex-direction:column; align-items:center; text-align:center;
  gap:4px; background:var(--cream-2); border:1px solid var(--cream-4); border-radius:var(--r);
  padding:var(--sp-4); text-decoration:none;
  transition:transform .15s ease, border-color .15s ease, box-shadow .15s ease}
.mega-card:hover{transform:translateY(-2px); border-color:var(--orange-light); box-shadow:0 10px 26px rgba(75,51,52,.12)}
.mega-card img{width:128px; height:128px; object-fit:contain; margin-bottom:6px}
.mega-name{font-family:var(--font-head); font-weight:600; font-size:.98rem; line-height:1.25; color:var(--brand)}
.mega-price{font-size:.92rem}
.mega-price s{color:var(--muted); font-weight:500; margin-right:6px}
.mega-price b{color:var(--sale); font-weight:700}
.mega-badge{position:absolute; top:10px; right:10px; background:var(--sale); color:#fff;
  font-size:.66rem; font-weight:700; letter-spacing:.05em; padding:3px 9px; border-radius:100px}
.mega-all{grid-column:1/-1; justify-self:center; font-family:var(--font-body); font-weight:700;
  font-size:.95rem; letter-spacing:.02em; color:var(--orange-dark); text-decoration:none; padding:6px 4px}
.mega-all:hover{color:var(--orange-darker); text-decoration:underline}
@media(max-width:900px){ /* mobil: kein Panel — „Unsere Produkte" verlinkt direkt auf plp.html */
  .mega{display:none}
  .nav-caret{display:none}
  .nav-item--mega{height:auto}
}
@media(max-width:860px){.topnav .nav-sec{display:none}}
@media(max-width:540px){.topnav{gap:14px} .topnav>a,.topnav .nav-link{font-size:.85rem}}

/* --- Footer (kanonisch) --- */
footer{background:var(--brand); color:var(--cream); padding:var(--sp-16) 0 var(--sp-8)}
.nl-block{max-width:var(--maxw); margin:0 auto var(--sp-12); text-align:center; padding:var(--sp-6) 28px 0}
.nl-block h2{color:var(--paper); margin-bottom:var(--sp-4)}
.nl-block p{color:var(--gold-light); margin-bottom:var(--sp-6)}
.nl-form{display:flex; gap:var(--sp-2); max-width:460px; margin:0 auto}
.nl-form input{flex:1; height:var(--btn-h); border-radius:var(--r-form); border:1px solid var(--gold);
  background:var(--paper); color:var(--brand); font-family:var(--font-body); font-size:.95rem; padding:0 18px}
.nl-form .btn{box-shadow:none}
.nl-demo{margin-top:var(--sp-4); margin-bottom:0; font-size:.82rem; opacity:.8}
.nl-demo{font-size:.8rem; color:var(--gold-light); opacity:.75; margin:var(--sp-4) 0 0}
@media(max-width:540px){.nl-form{flex-direction:column}}
.foot-cols{display:grid; grid-template-columns:repeat(3,1fr); gap:var(--sp-8); margin-bottom:var(--sp-12)}
.foot-cols b{font-family:var(--font-head); font-weight:700; display:block; margin-bottom:var(--sp-4); color:var(--paper)}
.foot-cols a{display:block; color:var(--gold-light); text-decoration:none; font-size:.9rem; padding:4px 0; opacity:.9}
.foot-cols a:hover{opacity:1; text-decoration:underline}
@media(max-width:700px){.foot-cols{grid-template-columns:1fr}}
.foot-bottom{border-top:1px solid rgba(235,216,178,.25); padding-top:var(--sp-6); display:flex;
  align-items:center; justify-content:space-between; gap:var(--sp-4); flex-wrap:wrap; font-size:.85rem; color:var(--gold-light)}
.foot-legal span{display:block}
.foot-sale{font-size:.8rem; opacity:.85; margin-top:4px}
.foot-social{display:flex; gap:var(--sp-4)}
.foot-social a{color:var(--gold-light); text-decoration:none; font-size:.9rem}
```

---

## (b) Topbar-HTML — ersetzt den kompletten Header-Block

Ersetzt wird der **gesamte `<header class="topbar">…</header>`-Block** (er enthält den bisherigen `<nav class="topnav">…</nav>`- bzw. `<nav class="nav">…</nav>`-Block samt Warenkorb-Link). Nav-Punkte, Reihenfolge und Megamenü-Karten exakt nach glow25.de-Vorbild (`site-structure.md` §1); Mini-Badges in `--sale`, Sale-Preise mit Streichpreis (Katalogpreise × 0,75, `site-map.md` §7).

```html
<!-- 2. HEADER (kanonische Topbar — Quelle: docs/nav-footer-kanon.md, UNVERÄNDERT übernehmen) -->
<header class="topbar">
  <div class="wrap">
    <a class="logo" href="homepage.html">glow<sup>25</sup></a>
    <nav class="topnav" aria-label="Hauptnavigation">
      <div class="nav-item--mega">
        <a class="nav-link" href="plp.html">Unsere Produkte<span class="nav-caret" aria-hidden="true"> ▾</span></a>
        <div class="mega" aria-label="Unsere Produkte — Auswahl">
          <div class="mega-inner">
            <a class="mega-card" href="pdp-lemon.html">
              <span class="mega-badge">−25%</span>
              <img src="assets/kollagen-plus-lemon.jpg" alt="Kollagen Plus Lemon">
              <span class="mega-name">Kollagen Plus Lemon</span>
              <span class="mega-price"><s>39,99 €</s><b>29,99 €</b></span>
            </a>
            <a class="mega-card" href="pdp-original.html">
              <span class="mega-badge">−25%</span>
              <img src="assets/kollagen-pulver-original.jpg" alt="Kollagen Pulver – Unser Original">
              <span class="mega-name">Kollagen Pulver – Unser Original</span>
              <span class="mega-price"><s>29,99 €</s><b>22,49 €</b></span>
            </a>
            <a class="mega-card" href="pdp.html">
              <span class="mega-badge">−25%</span>
              <img src="assets/kollagen-plus-freigestellt.png" alt="Kollagen Plus">
              <span class="mega-name">Kollagen Plus</span>
              <span class="mega-price"><s>39,99 €</s><b>29,99 €</b></span>
            </a>
            <a class="mega-card" href="pdp-intensiv.html">
              <span class="mega-badge">−25%</span>
              <img src="assets/kollagen-intensiv-packshot.jpg" alt="Kollagen Intensiv">
              <span class="mega-name">Kollagen Intensiv</span>
              <span class="mega-price"><s>49,99 €</s><b>37,49 €</b></span>
            </a>
            <a class="mega-all" href="plp.html">Alle anzeigen →</a>
          </div>
        </div>
      </div>
      <a href="bundles.html">Spar-Pakete</a>
      <a class="nav-sec" href="spar-abo.html">Spar-Abo</a>
      <a class="nav-sec" href="wissenschaft.html">Wissenschaft</a>
      <a class="nav-sec" href="ueber-uns.html">Über uns</a>
      <a class="cart" href="cart.html" aria-label="Warenkorb">🛒<span class="cart-count">0</span></a>
    </nav>
  </div>
</header>
```

---

## (c) Footer-HTML — ersetzt den kompletten `<footer>…</footer>`-Block

Struktur exakt nach `site-structure.md` §2 (Newsletter-Block + 3 Link-Spalten + Social + Colophon). Der Newsletter-Button ist bewusst **ohne Funktion** (`type="button"`, kein `alert`), dafür mit Inline-Demo-Hinweis. Alle Seiten außerhalb des Demo-Scopes: `href="#"` + `title="Außerhalb des Demo-Scopes"`. **Abweichung vom Live-Shop (dokumentiert):** Die 3 Spalten tragen im Live-Shop keine Überschriften — fürs Demo ergänzen wir „Shop & Marke / Service / Rechtliches" (`site-structure.md` §10).

```html
<!-- FOOTER (kanonisch — Quelle: docs/nav-footer-kanon.md, UNVERÄNDERT übernehmen) -->
<footer>
  <div class="nl-block">
    <h2>Werde Teil der Glow Community!</h2>
    <p>Melde dich jetzt für unseren Newsletter an und wir schenken dir einen Rabatt auf deine erste Bestellung.</p>
    <div class="nl-form">
      <input type="email" placeholder="Deine E-Mail-Adresse" aria-label="E-Mail-Adresse">
      <button class="btn" type="button">Anmelden</button>
    </div>
    <p class="nl-demo">Demo — die Newsletter-Anmeldung ist in dieser Vorschau ohne Funktion.</p>
  </div>
  <div class="wrap">
    <!-- Abweichung vom Live-Shop: Spalten-Überschriften nur im Demo (Original ohne Überschriften) -->
    <div class="foot-cols">
      <div>
        <b>Shop &amp; Marke</b>
        <a href="plp.html">Unsere Produkte</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Glow25 Original Stores</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Magazin</a>
        <a href="ueber-uns.html">Über uns</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Glow25 Stiftung</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Karriere</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Mein Konto</a>
      </div>
      <div>
        <b>Service</b>
        <a href="#" title="Außerhalb des Demo-Scopes">Häufige Fragen</a>
        <a href="#" title="Außerhalb des Demo-Scopes">60 Tage Garantie</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Versandarten</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Zahlungsarten</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Kontakt</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Für Geschäftskunden</a>
        <a href="wissenschaft.html">Wissenschaft</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Händlersuche</a>
        <a href="influencer-plp.html">Influencer &amp; Kooperationen</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Presse</a>
      </div>
      <div>
        <b>Rechtliches</b>
        <a href="#" title="Außerhalb des Demo-Scopes">Datenschutz</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Widerrufsrecht</a>
        <a href="#" title="Außerhalb des Demo-Scopes">AGB</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Abo-AGBs</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Impressum</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Vertrag hier kündigen</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Vertrag widerrufen</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Cookie-Einstellungen</a>
      </div>
    </div>
    <div class="foot-bottom">
      <div class="foot-legal">
        <span>© 2020 – 2026 www.glow25.de</span>
        <span class="foot-sale">💝 Valentinstag Days: 25 % auf alles mit Code LOVE25 · 16.–15. Februar 2027 — Demo der Valentinstags-Glow-Kampagne</span>
      </div>
      <div class="foot-social">
        <a href="#" title="Außerhalb des Demo-Scopes">Facebook</a>
        <a href="#" title="Außerhalb des Demo-Scopes">Instagram</a>
        <a href="#" title="Außerhalb des Demo-Scopes">WhatsApp</a>
      </div>
    </div>
  </div>
</footer>
```

---

## Einbau-Anleitung (Rollout, pro Seite exakt 3 Schritte)

1. **CSS:** Block (a) **ans Ende des `<style>`-Blocks** einfügen (direkt vor `</style>`, NACH der Responsive-Basis). Nichts Bestehendes löschen — der Kanon-Block überschreibt durch Reihenfolge.
2. **Topbar:** Den bestehenden `<header class="topbar">…</header>`-Block (inkl. des alten `<nav class="topnav">…</nav>` bzw. `<nav class="nav">…</nav>`) komplett durch Block (b) ersetzen. Die Countdown-Bar davor bleibt byte-gleich unangetastet.
3. **Footer:** Den bestehenden `<footer>…</footer>`-Block komplett durch Block (c) ersetzen. Falls die Seite einen Newsletter-Submit-Handler im `<script>` hat (z. B. `nlForm`/`nlOk`): entfernen — der kanonische Footer braucht **kein JS** und darf **kein `window.alert`** auslösen.

### Checkliste nach dem Einbau

- [ ] Hover/Fokus auf „Unsere Produkte" öffnet das Panel (Desktop ≥ 900px); Tab-Fokus durch die 4 Karten hält es offen (`:focus-within`).
- [ ] Unter 900px: kein Panel, „Unsere Produkte" springt direkt auf `plp.html`.
- [ ] Megamenü-Preise unverändert: Lemon 39,99 → 29,99 · Original 29,99 → 22,49 · Plus 39,99 → 29,99 · Intensiv 49,99 → 37,49 (alle −25 %, `site-map.md` §7).
- [ ] `.topbar` ist `position:sticky` (Voraussetzung fürs Panel) und der Seiten-Script setzt `topbar.style.top` unter die Countdown-Bar.
- [ ] Newsletter-Button klickt ins Leere (kein `alert`, kein Submit), Demo-Hinweis sichtbar.
- [ ] Footer-Links auf Demo-Seiten funktionieren (`plp.html`, `ueber-uns.html`, `wissenschaft.html`, `influencer-plp.html`); alle übrigen `href="#"` mit `title="Außerhalb des Demo-Scopes"`.
- [ ] Hub-Chip unten links (`<a class="hub-chip" href="valentinstags-glow-sale.html">💝 Valentinstags Glow Hub</a>`) ist weiterhin vorhanden — er ist NICHT Teil dieser Blöcke und bleibt bestehen.
- [ ] Kein Playfair/Serif außerhalb von `.logo`.
