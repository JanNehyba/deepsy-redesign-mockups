# DeePsy — redesign prototyp

Klikatelný HTML prototyp **modernizace** DeePsy — klinického monitorovacího systému
pro psychoterapeuty. Modernizuje stávající design (tyrkysová paleta, glass card, MUNI/TAČR
branding) — **ne nahrazuje cizím designem**.

**Otevřít:** [jannehyba.github.io/deepsy-redesign-mockups](https://jannehyba.github.io/deepsy-redesign-mockups/)

## Obsah

Šest klíčových obrazovek implementujících čtyřúrovňovou hierarchii DeePsy:

| Obrazovka | Úroveň |
|---|---|
| [Dashboard](dashboard.html) | 1 — terapeut (news feed + 4 klikací karty) |
| [Seznam klientů](clients.html) | 1 — terapeut (status-alerts: outcome / suicidalita / process) |
| [Detail klienta](client.html) | 2 — klient (2-sloupcový profil + epizody, BEZ tabů) |
| [Detail epizody](episode.html) | 3 — epizoda (meta + MKN-10 + tabs instrumentů + ZingChart) |
| [Detail sezení](session.html) | 4 — sezení (5 reálných tabů: Dotazníky / Poznámka 8 sekcí / Dekurz / Přepis / Grafy NLP) |
| [Landing page](landing.html) | veřejná (MUNI/TAČR/BUT branding, ne SaaS pitch) |

Kompletní mapování každého prvku → nový status (Zachováno / Modernizováno / Přesunuto /
Zrušeno) najdeš v [IA.md](IA.md).

## Co tento prototyp řeší

- **Modernizace, ne náhrada** — zachovává DeePsy brand a strukturu rout, modernizuje vizuál
- **4-úrovňová hierarchie:** Terapeut → Klient → Epizoda → Sezení
- **AI poznámka 8 sekcí** přesně dle `app/Config/TherapyNote/structure.php` (data,
  questionnaire_summary, risk_assessment, clinical_hypotheses, constructs, progress,
  alliance, plan)
- **Status alerts** (outcome / suicidalita / process) s explicitní legendou
- **MKN-10 diagnózy** s primary star
- **ZingChart graf** s trajektorií + populačním pásmem + predikcí
- **Dekurz** pro pojišťovnu (MKN-10, IČP, IČZ)
- **Sekundární menu → `⋯` dropdown** v hlavičce každého objektu

## Co tento prototyp NEdělá

- **Není to reálná aplikace** — žádná DB, žádné přihlášení
- **Není to v PHP/Bootstrap** — pro implementaci je potřeba zportovat do `app/Views/`
- **Neukazuje 100 % aplikace** — jen 7 klíčových obrazovek z ~55. Doplnit lze stejnými pravidly.

## Designové parametry

| | |
|---|---|
| Brand barva | `#0FA9C6` (DeePsy tyrkysová modernizovaná z původní `#00b7d6`) |
| Pozadí | Tmavé tyrkysové s waves motivem (zachováno) |
| Glass card | Bílá karta uprostřed (zachováno) |
| Typografie | Inter (Google Fonts) — modernizace z Montserrat |
| Framework | Tailwind CSS přes CDN + design tokens v `styles.css` |
| Layout | Max 1280 px, responsive |
| Ikony | Inline SVG (lucide-icons style) |

## Vztah ke zdrojové aplikaci

Tento repo obsahuje **jen statický prototyp**. Reálná aplikace DeePsy
(PHP, CodeIgniter 4, Bootstrap 4) je v privátním repu — pro implementaci
designu slouží jako vstup pro designera nebo pro AI nástroj (Claude Code + Figma MCP).

## Changelog

- **2026-05-24 v2.0** — Kompletně přepsáno na základě reálných screenshotů a PHP views.
- **2026-05-24 v1.0** — První verze (sage green, SOAP, 3 úrovně) — neodpovídala DeePsy.
