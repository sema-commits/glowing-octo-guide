# Valentinstags Glow Sale — Kampagnen-Paket

Gebaut aus `docs/sale-spec.json` nach `docs/sale-playbook.md` + `docs/sale-builder-anleitung.md`.
Referenz-Muster: Summer Glow Sale (Juli 2026).

## Startpunkt

**[`valentinstags-glow-sale.html`](valentinstags-glow-sale.html) — der Kampagnen-Hub.** Von dort verlinken alle 21 Assets: Docs, Shop-Layer, Bestandskunden-Sale, Channels, Care.

## Kampagne in Zahlen

- **Zeitraum:** Do 11. – Mo 15. Februar 2027 (5 Tage · Flash-Sale)
- **Rabatt:** 25 % sitewide mit Code **`LOVE25`** · Staffeln 3er −30 % · 6er −35 %
- **MOV:** 30 € vor Rabatt
- **GWP-Finale:** Valentins-Überraschung ab 69 € nach Rabatt · **nur 14.–15.2.** · Reveal-Disziplin
- **Märkte:** DE · AT · CH (Sprache: de)
- **Influencer:** 30 % persönlicher Code
- **Kanäle:** Shop-Layer · Long-LP · Kurz-LP · Listicle · 6 Mails · 5 Social Posts · Paid Ads (3 Angles) · Influencer-Track · Care-Makros

## Ordner-Struktur

```
campaigns/valentinstags-glow-sale/
├── valentinstags-glow-sale.html   Hub (interne Übersicht)
├── README.md                       diese Datei
├── FLAGS.md                        was Rafael noch braucht (Priorisiert)
├── docs/
│   ├── sale-spec.json              Spec vom Wizard (Single Source)
│   ├── campaign-brief.md           Story · Hooks · Copy-Direktion pro Asset
│   ├── site-map.md                 Preisliste · CATALOG · Deadlines · Asset-Herkunft
│   ├── design-kit.md               Tokens (--sale: #b04658 · --sale-tint: #fbebed)
│   ├── nav-footer-kanon.md         Nav + Footer byte-identisch
│   ├── sale-playbook.md            das Regelwerk (Kanon)
│   └── sale-builder-anleitung.md   Bedienung (Kanon)
├── assets/                          Bilder & Video (großteils zu generieren, siehe FLAGS.md)
├── emails/                          Klaviyo-Bodies (optional, siehe Hub-Paket-Kontrakt)
├── homepage.html · plp.html · pdp.html + pdp-*.html · cart.html · spar-abo.html
├── bundles.html · wissenschaft.html · ueber-uns.html
├── lp1.html · lp2.html · listicle.html · danke.html
├── emails.html · social.html · ads.html
├── briefings.html · influencer-plp.html · macros.html
```

## Vor Go-Live

Bitte `FLAGS.md` durchgehen (Priorität 1 → 6). Die wichtigsten Blocker:

1. **Valentins-Überraschung:** Wert, Stückzahl, Inhalt liefern (`FLAG:ZAHL`, `FLAG:FAKTEN`)
2. **`GWP_DEMO`** in `lp1.html` (2×) und `cart.html` (1×) auf `false`
3. **Hero-Assets** generieren (Rosé/Kerzenlicht/Wachssiegel — glow25.de-CDN hat sie nicht)
4. **Testimonials** durch verifizierte Stimmen ersetzen (alle sind `(Beispiel)` gekennzeichnet)
5. **`emails.html` von 8 → 6 Mails** komprimieren (Flash-Sale, `docs/campaign-brief.md` §5.6)
6. **`social.html` von 7 → 5 Posts** kürzen (`docs/campaign-brief.md` §5.7)
