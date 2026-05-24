# Redesign DeePsy — Informační architektura a mapování prvků

> **Verze 2.0 (přepsaná na základě reálných screenshotů + PHP views).**
> Předchozí verze 1.0 mylně předpokládala 3-úrovňovou hierarchii. Reálná DeePsy má **4 úrovně** (Terapeut → Klient → Epizoda → Sezení) a tento dokument je s tím sladěn.

---

## 1. Čtyři úrovně reálné DeePsy

```
ÚROVEŇ 1 — TERAPEUT (aplikace celkově)
  Top nav: Domů · Klienti · Epizody · Statistiky · Návod    [Jan N. ▾]
  Subnav: kontextové akce (např. "Nový klient", filter "Aktivní/Neaktivní")

ÚROVEŇ 2 — KLIENT (uvnitř jednoho klienta)
  Žádné taby. Dvousloupcový profil:
    Levý sloupec: demografie + souhlasy + initial measurement instrumenty
    Pravý sloupec: seznam epizod (aktivní + uzavřené)

ÚROVEŇ 3 — EPIZODA (uvnitř jedné epizody — terapeutický průběh)
  Komplex: levý sloupec meta (vlastník, projekt, setting, MKN-10 diagnózy)
           pravý sloupec tabs klientů (pokud více klientů v epizodě)
           dole: tabs s instrumenty + ZingChart grafy + tabulky položek

ÚROVEŇ 4 — SEZENÍ (uvnitř jednoho sezení — jednorázové setkání)
  5 tabů: Dotazníky · Poznámka · Dekurz · Přepis · Grafy
  Alternativní stav (bez nahrávky): tab "Nahrávka" (upload)
```

> **Pozn.:** Toto **není zjednodušení současné struktury** — je to **přesná replika reálné DeePsy** s drobnými ergonomickými vylepšeními. Žádné zrušení epizody, žádné slučování s klientem.

---

## 2. Mapovací tabulka: každý starý prvek → nový status

Legenda:
- **🟢 ZACHOVÁNO** — prvek zůstává beze změny funkčnosti, jen modernizovaný vzhled
- **🔵 MODERNIZOVÁNO** — funkce stejná, ale jinak rozložená / pojmenovaná pro lepší UX
- **🟡 PŘESUNUTO** — funkce zůstává, ale je dostupná z jiného místa (např. user menu místo top nav)
- **🟠 STAV-RESPONSIVE** — komponenta má nový aktivně-pasivní stav (loading, error, empty)
- **🔴 ZRUŠENO** — funkce odstraněna (vždy s důvodem)

### 2.1 Globální navigace

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| Hlavní top nav (Domů / Klienti / Epizody / Statistiky / Návod) | 🟢 ZACHOVÁNO | Modernizováno: glass s blurem, Inter font místo Montserrat |
| Bootstrap navbar-dark | 🔵 MODERNIZOVÁNO | Custom sticky nav s tlumenějším pozadím |
| Sekundární kontextové menu (pruh pod top nav) | 🔵 MODERNIZOVÁNO | Zachován jako "subnav" pill bar s primární akcí vpravo |
| Glass card layout (matný uprostřed na tmavém pozadí) | 🟢 ZACHOVÁNO | Modernizováno: čistší stíny, větší radius |
| Logo "DeePsy" vlevo (zelená/aqua) | 🟢 ZACHOVÁNO | Modernizováno: brand-light barva, lepší letter-spacing |
| User dropdown vpravo nahoře ("Jan Nehyba") | 🟡 PŘESUNUTO | Rozšířen o víc položek (Štítky, Odznaky, Export dat — dříve byly v top nav) |
| Cookie consent banner (fix bottom) | 🟢 ZACHOVÁNO | Modernizováno: světlejší pozadí, brand-color border |
| Footer s MUNI / TAČR / BUT logy | 🟢 ZACHOVÁNO | Modernizováno: lepší typografie, hover na opacity |
| Background gradient (tmavé tyrkysové vlnky) | 🟢 ZACHOVÁNO | Modernizováno: jemnější gradient, méně "rušivý" motiv |

### 2.2 Dashboard (úroveň 1)

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| News feed (zprávy s prioritou high/normal) | 🟢 ZACHOVÁNO | Modernizováno: priority pilulky, NEW badge výraznější |
| 4 klikací karty vpravo (Vyplň sezení / Něco se pokazilo / Příručka / DeePsy info) | 🟢 ZACHOVÁNO | Identicky, modernizováno barevné odlišení |
| Oranžová karta "Vyplň prosím sezení" (CTA) | 🟢 ZACHOVÁNO | Modernizováno: warning paleta, větší ikona |
| Alert "Periodické měření terapeuta" | 🟢 ZACHOVÁNO | Modernizováno: dismissable, jasný CTA |
| Alert "Consent upgrade" | 🟠 STAV-RESPONSIVE | Modernizováno: zobrazí se jen pokud relevant, jinak skryto |
| Admin Edit/Delete tlačítka u zpráv | 🟡 PŘESUNUTO | Do `⋯` dropdownu zprávy (méně vizuálního šumu) |
| Pagination zpráv | 🔵 MODERNIZOVÁNO | "Načíst starší zprávy" tlačítko místo číslovaného stránkování |

### 2.3 Klienti — list (úroveň 1)

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| Tabulka klientů (jméno, e-mail, # epizod, status alerts) | 🟢 ZACHOVÁNO | Modernizováno: lepší typografie, hover, klikatelný řádek |
| Switch Aktivní/Neaktivní (pill) | 🟢 ZACHOVÁNO | V subnav baru |
| Search input + clear ikona | 🟢 ZACHOVÁNO | Modernizováno: lupa ikona v inputu, fokus efekt |
| Filter dropdown | 🟢 ZACHOVÁNO | Modernizováno: ikona "filtry" tlačítka |
| Status-outcome / suicidality / process ikony | 🟢 ZACHOVÁNO | Modernizováno: explicitní legenda pod tabulkou, lepší kontrast |
| Sort header (sortable columns) | 🟢 ZACHOVÁNO | Modernizováno: uppercase, jemnější šipky |
| "Klient bez souhlasu" warning | 🟢 ZACHOVÁNO | Modernizováno: jasná červená ikona pod jménem |
| Pagination | 🟢 ZACHOVÁNO | Modernizováno: pill design |
| "+ Nový klient" tlačítko | 🟢 ZACHOVÁNO | V subnav vpravo, warning barva (jako v DeePsy) |
| Stav "Žádné záznamy" (empty) | 🟠 STAV-RESPONSIVE | Modernizováno: friendly empty state s CTA |

### 2.4 Klient — view (úroveň 2)

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| H1 "JMÉNO KLIENTA" | 🟢 ZACHOVÁNO | Modernizováno: slash prefix "/", capitalize jako "Pepa Veverka" |
| Levý sloupec: demografie (věk, pohlaví, vzdělání, …) | 🟢 ZACHOVÁNO | Modernizováno: definition list, lepší vertikální rytmus |
| Souhlasy (povinný + s nahráváním) status | 🟢 ZACHOVÁNO | Modernizováno: explicit pill (granted / not granted / outdated) |
| Initial / pre_episode instrumenty | 🟢 ZACHOVÁNO | Modernizováno: collapsible sekce, ZingChart inline |
| Pravý sloupec: seznam epizod | 🟢 ZACHOVÁNO | Modernizováno: karta per epizoda s metadata + status pill |
| Aktivní vs uzavřená epizoda | 🟢 ZACHOVÁNO | Modernizováno: jasná pill barva (success / closed) |
| Sekundární menu (Upravit / Smazat / Nová epizoda / Export) | 🔵 MODERNIZOVÁNO | Sloučeno do `⋯` dropdownu v hlavičce; primární "Nová epizoda" zůstává jako tlačítko |
| "Measure retake" button (modal) | 🟢 ZACHOVÁNO | Modernizováno: stejný modal, čistší rozložení |
| Rodné číslo, pojišťovna | 🟢 ZACHOVÁNO | Zachováno (povinné pro dekurz) |
| Tab navigace KLIENTA | 🔴 ZRUŠENO | **Klient v DeePsy taby nemá** — moje předchozí mockup byl chybný. Klient je 2-sloupcový profil. |

### 2.5 Epizody — list (úroveň 1)

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| Tabulka epizod (název, první/poslední sezení, # sezení, alerts) | 🟢 ZACHOVÁNO | Modernizováno: stejně jako klienti |
| Switch Aktivní/Neaktivní | 🟢 ZACHOVÁNO | Modernizováno: subnav pill |
| Filter setting + label (optgroup) | 🟢 ZACHOVÁNO | Modernizováno: dropdown s ikonami |
| Alert "suggested closing" | 🟠 STAV-RESPONSIVE | Modernizováno: badge u řádku |
| Alert "post-episode unanswered" | 🟠 STAV-RESPONSIVE | Modernizováno: badge u řádku |
| Search | 🟢 ZACHOVÁNO | Stejný styl jako u klientů |
| "+ Nová epizoda" | 🟢 ZACHOVÁNO | V subnav, warning barva |

### 2.6 Epizoda — view (úroveň 3, NEJSLOŽITĚJŠÍ)

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| Levý sloupec metadata (vlastník, název, time, setting, projekt, pracoviště, MKN-10) | 🟢 ZACHOVÁNO | Modernizováno: card s clear visual hierarchy |
| Pravý sloupec tabs klientů (pokud více klientů) | 🟢 ZACHOVÁNO | Modernizováno: pill switcher pokud max 3, dropdown pokud více |
| Tabs s instrumenty (ORS, SRS, CORE-10, …) | 🟢 ZACHOVÁNO | Modernizováno: scrollovatelný horizontální tab bar |
| ZingChart grafy per instrument | 🟢 ZACHOVÁNO | Modernizováno: subtle styling — bílé pozadí, tlumené barvy, normy jako band |
| Predicted trajectory band | 🟢 ZACHOVÁNO | Modernizováno: jemnější vizuál (dashed border, alpha background) |
| Tabulka položek (`Charts::itemTable`) | 🟢 ZACHOVÁNO | Modernizováno: lepší padding, brand pill u skóre |
| MKN-10 diagnózy s primary/secondary | 🟢 ZACHOVÁNO | Modernizováno: brand pill s ⭐ ikonou pro primární |
| Diagnosis search (autocomplete) | 🟢 ZACHOVÁNO | Modernizováno: search dropdown v stylu Linear/Notion |
| Toggle viditelnosti řad grafu | 🟢 ZACHOVÁNO | Modernizováno: legenda s checkboxy nad grafem |
| Sekundární menu (Edit / Manage clients / Close / Manage access / Notes / Export / Delete) | 🔵 MODERNIZOVÁNO | Sloučeno do `⋯` dropdownu, primární "Zaznamenat sezení" tlačítko |
| Measure modal — 3 způsoby (direct / email / link) | 🟢 ZACHOVÁNO | Modernizováno: jednotnější vizuál tří voleb |

### 2.7 Sezení — view (úroveň 4, HLAVNÍ PRACOVNÍ OBRAZOVKA)

| Současný prvek | Status | Nová podoba / důvod |
|---|---|---|
| H1 "X. sezení (datum) — jméno klienta" | 🟢 ZACHOVÁNO | Modernizováno: pořadové číslo jako date-card, jméno klienta jako breadcrumb |
| Prev/Next navigace sezení | 🟢 ZACHOVÁNO | Modernizováno: ikony šipky v breadcrumbu |
| Tab 1: **Dotazníky** (pre/post, klient/terapeut) | 🟢 ZACHOVÁNO | Modernizováno: jasnější rozdělení client vs therapist measurements |
| Tab 2: **Poznámka** (AI, 8 sekcí) | 🟢 ZACHOVÁNO | Modernizováno: každá sekce má svůj card, subsekce, badge AI |
| Tab 3: **Dekurz** (oficiální záznam pro pojišťovnu) | 🟢 ZACHOVÁNO | Modernizováno: jasný metadata header, diagnostika pill |
| Tab 4: **Přepis** (audio + tabulka přepisu) | 🟢 ZACHOVÁNO | Modernizováno: waveform, sticky audio player, hover na větě |
| Tab 5: **Grafy** (NLP analýzy — rychlost řeči, sentiment, čas slov) | 🟢 ZACHOVÁNO | Modernizováno: cards per chart, legenda jednotná |
| Alternativní stav (bez nahrávky) → Tab "Nahrávka" | 🟢 ZACHOVÁNO | Modernizováno: drag&drop center, progress bar |
| Stav "Generuje se přepis" (spinner) | 🟠 STAV-RESPONSIVE | Modernizováno: jasný progress card v tabu, kde čekáme |
| Stav "Generuje se AI poznámka" | 🟠 STAV-RESPONSIVE | Modernizováno: progress card s krokem 1/8, 2/8, … |
| Stav "AI poznámka neschválená" (žluté warning) | 🟢 ZACHOVÁNO | Modernizováno: warning banner v hlavičce tabu |
| Stav "AI poznámka schválená" (modrá lišta) | 🟢 ZACHOVÁNO | Modernizováno: success banner s timestampem + autorem |
| Bubble toolbar editor (AI poznámka + Dekurz) | 🟢 ZACHOVÁNO | Modernizováno: tlumené ikony, jasný hover, fade-in |
| Generate / Regenerate button | 🟢 ZACHOVÁNO | Modernizováno: jasné primary tlačítko, ikona |
| Approve / Unapprove button | 🟢 ZACHOVÁNO | Modernizováno: jasné success pill s ikonou |
| Sentiment NLP grafy (klient + terapeut) | 🟢 ZACHOVÁNO | Modernizováno: stejná paleta jako ostatní grafy |
| Audio player + synchronizace přepisu | 🟢 ZACHOVÁNO | Modernizováno: sticky player nad přepisem, brand color |
| Auto-save indicator | 🟠 STAV-RESPONSIVE | Modernizováno: subtle "Uloženo před 5 s" v patičce tabu |
| Set diagnosis (autocomplete MKN-10) v Dekurzu | 🟢 ZACHOVÁNO | Modernizováno: jednotný search dropdown |
| Retranscribe button | 🟢 ZACHOVÁNO | Modernizováno: secondary button v transcript stav |

### 2.8 Sekce AI poznámky — 8 sekcí (přesné mapování)

| Klíč | Label v UI (čeština) | Subsekce |
|---|---|---|
| `data` | DATA | Hlavní témata · Problémy a symptomy · Terapeutické cíle · Zdroje a silné stránky · Důležité osoby |
| `questionnaire_summary` | HODNOCENÍ — Sumarizace dotazníků | Aktuální skóry · Analýza změny · Klinická interpretace |
| `risk_assessment` | HODNOCENÍ — Hodnocení rizika | Riziko sebevraždy · Sebepoškozování · Návykové látky · Bezpečnostní plán |
| `clinical_hypotheses` | HODNOCENÍ — Klinické hypotézy | Hypotézy (KBT / psychodynamický / systemický / existenciální) |
| `constructs` | HODNOCENÍ — Konstrukty / Fenomény | Identifikované fenomény · Nejisté fenomény |
| `progress` | HODNOCENÍ — Hodnocení změny / progresu | Zlepšení · Beze změny · Zhoršení · Pozorování terapeuta |
| `alliance` | HODNOCENÍ — Terapeutická aliance | Kvalita aliance · Emoční pouto · Spolupráce · Brzdící faktory · Doporučení |
| `plan` | PLÁN | Terapeutický plán · Nevyřešené problémy · Úkoly mezi sezeními · Doporučení · Krizové plánování |

Zdroj pravdy: app/Config/TherapyNote/structure.php (v privátním repu).

### 2.9 Měřicí flow (klientské dotazníky) — úroveň "měření"

| Současný prvek | Status |
|---|---|
| Layout bez navigace, soustředěný | 🟢 ZACHOVÁNO |
| Likert tabulka | 🟢 ZACHOVÁNO (modernizovaná typografie) |
| Sémantický diferenciál | 🟢 ZACHOVÁNO |
| N/A sloupec | 🟢 ZACHOVÁNO |
| Pagination uvnitř instrumentu | 🟢 ZACHOVÁNO |
| Reject flow | 🟢 ZACHOVÁNO |
| Finished obrazovka | 🟢 ZACHOVÁNO |

> Tento layout v reálné DeePsy už **je čistý a soustředěný** — designově není moc co měnit, jen modernizovat typografii a spacing.

### 2.10 Veřejné stránky

| Prvek | Status |
|---|---|
| Landing (`/`) — marketing | 🔵 MODERNIZOVÁNO (zachovat MUNI/TAČR/výzkumný kontext, ne změnit na SaaS pitch) |
| `/about/team` | 🟢 ZACHOVÁNO |
| `/about/howto` (FAQ) | 🟢 ZACHOVÁNO |
| `/about/client` | 🟢 ZACHOVÁNO |
| `/about/publications` | 🟢 ZACHOVÁNO |
| `/about/insurance` | 🟢 ZACHOVÁNO |
| `/login` | 🔵 MODERNIZOVÁNO |
| `/register` (multi-step) | 🟢 ZACHOVÁNO |
| Souhlasy (`/consents/*`) | 🟢 ZACHOVÁNO |

### 2.11 Admin role

| Prvek | Status |
|---|---|
| `/projects/list`, `/view`, `/edit` | 🔵 MODERNIZOVÁNO (komplexní editor, ale UI principů zachováno) |
| `/users/list`, `/edit` | 🟢 ZACHOVÁNO |
| `/sites/list`, `/view`, `/edit` | 🟢 ZACHOVÁNO |
| `/adminclients/find` | 🟢 ZACHOVÁNO |

### 2.12 Co je VÝSLOVNĚ ZRUŠENO

| Prvek | Důvod |
|---|---|
| Taby na detailu klienta | Klient je 2-sloupcový profil, ne tabbed view (současná DeePsy taby nemá) |
| SOAP formát AI poznámky | DeePsy používá 8 vlastních sekcí, ne SOAP |
| Statistické "stat cards" na dashboardu ("28 aktivních klientů") | Dashboard má news feed + 4 karty, ne dashboard analytics |
| Generický SaaS landing | Landing zachová výzkumný/MUNI kontext |
| Sloučení epizody do klienta | Epizoda zůstává samostatným objektem (úroveň 3) |

---

## 3. Řešení duplicit (z předchozí verze IA — stále platné)

### 3.1 Top nav vs sidebar
DeePsy sidebar **nemá** (nikdy neměla). Top nav je dostatečný pro 5 sekcí. ✅ ZACHOVÁNO.

### 3.2 Vnořené taby
DeePsy nemá problém s vnořenými taby (sezení nemá nadřazený tab klienta) — současný DeePsy to už řeší správně. Pouze v `episodes/view` jsou dva pruhy: pill switcher klientů (pokud více klientů v epizodě) + tabs instrumentů. To je legitimní (klienti × instrumenty = matice).

### 3.3 Akce na víc místech
Současná DeePsy má sekundární menu s 5–7 akcemi. **Sloučím do `⋯` dropdownu v hlavičce**, primární akci (např. "Nová epizoda") zachovám jako tlačítko vpravo.

### 3.4 Breadcrumb vs hlavička
Současná DeePsy nemá breadcrumb (jen H1). Přidám subtle breadcrumb pro úrovně 3 a 4 (Klient / Epizoda / Sezení) v subnav řádku.

---

## 4. Vizuální principy (verze 2.0)

- **Paleta:** zachovat DeePsy tyrkysovou (#00b7d6 → mírně modernizováno na #0FA9C6 pro AA kontrast)
- **Pozadí:** tmavé tyrkysové s waves motivem ✅ ZACHOVÁNO (DeePsy DNA)
- **Glass card:** bílá karta uprostřed s jemným stínem ✅ ZACHOVÁNO
- **Typografie:** Inter (Google Fonts) místo Montserrat — lepší legibilita pro dlouhé texty AI poznámek
- **Akcentní:** sage green vyřazena, oranžová (warning #D97706) pro CTA jako v DeePsy
- **Ikony:** Font Awesome (současné) nebo Lucide — nutno sjednotit; navrhuji Lucide pro modernější vzhled (FA tradiční medical)
- **Status-icon:** 3 indikátory (outcome / suicidality / process) — explicitní legenda

---

## 5. HTML mockupy implementující tuto IA

V tento prototyp najdeš 7 klikatelných stránek:

| Soubor | Úroveň | Co ukazuje |
|---|---|---|
| `index.html` | rozcestník | Seznam mockupů + status-mapa prvků |
| `dashboard.html` | 1 | News feed + 4 karty + periodic measurement alert |
| `clients.html` | 1 | Tabulka klientů s 3 status-alert ikonami, search, filter, "+ Nový klient" |
| `client.html` | 2 | 2-sloupcový profil (demografie + epizody), bez tabů |
| `episode.html` | 3 | Meta + tabs klientů (pill) + tabs instrumentů + ZingChart + MKN-10 |
| `session.html` | 4 | 5 tabů: Dotazníky / Poznámka 8 sekcí / Dekurz / Přepis (audio + tabulka) / Grafy NLP |
| `landing.html` | veřejná | MUNI/TAČR research kontext (ne SaaS pitch) |

---

## 6. Co je v rozsahu tohoto prototypu vs co ne

### V rozsahu
- 7 klíčových obrazovek z ~55 v DeePsy
- 3 hlavní úrovně (terapeut → klient → epizoda → sezení)
- Modernizace **vizuální vrstvy**, ne změna struktury

### Mimo rozsah (přijde později)
- Admin obrazovky (`/projects/*`, `/users/*`, `/sites/*`)
- Měřicí flow (`/m/{linkID}/*`) — DeePsy už je čistý
- Souhlasy (`/consents/*`) — DeePsy už je čistý
- Statistiky (`/indivstats`) — komplexní filtry + grafy, vyžaduje další iteraci
- Štítky (`/labels`), Odznaky (`/badges`) — minoritní obrazovky
- Account / nastavení — formuláře, jednoduché

### Co prototyp NEdělá
- Není to reálná aplikace (žádná DB)
- Není to v PHP/Bootstrap (Tailwind CDN, port do PHP přijde v Kroku 2 podle REDESIGN_OVERVIEW.md (v privátním repu))
- Není to konec — designer / Krok 3 doplní zbývajících ~50 obrazovek podle stejných pravidel

---

## 7. Reference

- tento prototyp — HTML mockupy
- REDESIGN_OVERVIEW.md (v privátním repu) — rozcestník redesignu
- REDESIGN_STEP1_V0.md (v privátním repu) — návod ke v0.app (alternativa)
- design_podklady.md (v privátním repu) — kompletní brief pro designera (811 řádků)
- design-screenshots/ (v privátním repu) — 104 PNG screenshotů reálné DeePsy
- app/Config/TherapyNote/structure.php (v privátním repu) — zdroj pravdy pro AI sekce
- app/Views/sessions_view.php (v privátním repu) — zdroj pravdy pro session tabs

## 8. Changelog

- **2026-05-24 v2.0** — Kompletně přepsáno. Verze 1.0 mylně předpokládala 3 úrovně a SOAP AI poznámky. Verze 2.0 přesně replikuje reálnou DeePsy (4 úrovně, 8 AI sekcí, modernizace, ne restrukturace).
- **2026-05-24 v1.0** — Vytvořeno (chybné předpoklady, nepoužívat).
