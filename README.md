# DeePsy — redesign prototyp

Klikatelný HTML prototyp nové verze [DeePsy](https://deepsy.cz) — klinického
monitorovacího systému pro psychoterapeuty.

**Otevřít:** [jannehyba.github.io/deepsy-redesign-mockups](https://jannehyba.github.io/deepsy-redesign-mockups/)

## Co je v tomto prototypu

Šest klíčových obrazovek implementujících novou 3-úrovňovou informační
architekturu (viz [IA.md](IA.md)):

| Obrazovka | Úroveň |
|---|---|
| [Dashboard](dashboard.html) | 1 — terapeut |
| [Seznam klientů](clients.html) | 1 — terapeut |
| [Detail klienta](client.html) | 2 — klient (5 tabů) |
| [Detail sezení](session.html) | 3 — sezení (5 tabů) |
| [Landing page](landing.html) | veřejná |

## Co tento prototyp řeší

- **3-úrovňová architektura:** terapeut → klient → sezení
- **Žádný sidebar** — veškerá navigace přes top nav, taby a breadcrumby
- **Jen jeden řádek tabů viditelný v daný moment** — v sezení nevidíš klientovy taby
- **Všechny akce v jednom `⋯` dropdownu** v hlavičce objektu
- **Breadcrumb = navigace, hlavička = info** — žádné duplikace
- **Epizoda jako sekce** uvnitř klienta, ne samostatný objekt — redukce hierarchie

## Co tento prototyp NEdělá

- **Není to reálná aplikace** — žádná databáze, žádné přihlášení
- **Není to v PHP** — pro implementaci je potřeba zportovat do reálného Monitoru
- **Neukazuje úplně všechno** — jen 6 klíčových obrazovek z ~60 v Monitoru

## Designové parametry

| | |
|---|---|
| Paleta | Off-white pozadí (#FAFAF8), sage green akcent (#6B8E6F), warm dark gray text |
| Typografie | Inter (Google Fonts) — 400/500/600/700 |
| Framework | Tailwind CSS přes CDN + custom design tokens v `styles.css` |
| Layout | Max šířka 1280 px, mobile-first responsive |
| Ikony | Inline SVG (lucide-icons style) |

## Vztah ke zdrojové aplikaci

Tento repo obsahuje **jen statický prototyp**. Reálná aplikace DeePsy
(PHP, CodeIgniter 4, Bootstrap 4) je v privátním repu. Pro implementaci
designu slouží jako vstup pro designera nebo pro AI nástroj (Claude Code
+ Figma MCP).

---

Vytvořeno 2026-05-24 jako vizuální cíl pro redesign DeePsy.
