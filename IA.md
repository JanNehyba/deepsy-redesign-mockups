# Redesign DeePsy — Informační architektura

> **Tento dokument popisuje, JAK je nová verze DeePsy strukturovaná** — jaké jsou úrovně navigace, jak se mezi nimi pohybuje, jak je řešena duplicita menu. Slouží jako základ pro tento prototyp (HTML mockupy) (HTML mockupy) a později pro implementaci v PHP.

---

## 1. Tři úrovně

DeePsy má jednu hlavní hierarchii: **Terapeut → Klient → Sezení**. Vše ostatní (epizoda, dotazníky, AI poznámky, štítky) jsou **podřízené koncepty** existující uvnitř těchto tří úrovní.

```
┌──────────────────────────────────────────────────────────────────────┐
│ ÚROVEŇ 1 — TERAPEUT (top-level aplikace)                             │
│   Stránky: Dashboard, Klienti, Statistiky, Štítky, Účet, Data        │
│   Co tu řešíš: orientace v aplikaci, přehled vlastní práce          │
├──────────────────────────────────────────────────────────────────────┤
│ ÚROVEŇ 2 — KLIENT (uvnitř jednoho klienta)                           │
│   Taby: Přehled, Sezení, Dotazníky, AI poznámky, Nastavení           │
│   Co tu řešíš: vše o jednom konkrétním klientovi                     │
│   Epizoda: schovaná do tabu "Přehled" jako sekce                     │
├──────────────────────────────────────────────────────────────────────┤
│ ÚROVEŇ 3 — SEZENÍ (uvnitř jednoho sezení)                            │
│   Taby: Přehled, Nahrávka, Přepis, AI poznámka, Dotazníky            │
│   Co tu řešíš: detaily jednoho konkrétního sezení                    │
└──────────────────────────────────────────────────────────────────────┘
```

**Klíčové pravidlo:** Na jakékoli stránce v aplikaci jsi **právě v jedné z těchto tří úrovní**. Nikdy ne ve dvou naráz. To je rozdíl oproti současné DeePsy, kde se úrovně mísí (klient otevřený jako modal nad seznamem, atd.).

---

## 2. Úroveň 1 — Terapeut

### 2.1 Co je v ní

Stránky, které **nejsou vázané na konkrétního klienta nebo sezení**:

| URL | Účel |
|---|---|
| `/dashboard` | Hlavní rozcestník — co se dnes děje, kdo má brzy sezení, výjimky |
| `/clients/list` | Seznam všech tvých klientů (aktivní + uzavření) |
| `/clients/edit` | Vytvoření nového klienta |
| `/episodes/list` | (zrušit / sloučit s klienty — viz Sekce 4) |
| `/indivstats` | Statistiky napříč klienty |
| `/labels` | Tvé štítky / odznaky |
| `/data` | Export dat |
| `/account/*` | Tvůj účet, heslo, souhlasy, šablona poznámek |
| `/guide`, `/dashboard/helpdesk` | Nápověda |

### 2.2 Navigace na úrovni 1

**Pouze top nav.** Žádný sidebar.

```
┌──────────────────────────────────────────────────────────────────────┐
│ DeePsy  |  Dashboard   Klienti   Statistiky        Jan N. ▾   ⋯     │
└──────────────────────────────────────────────────────────────────────┘
```

- **Vlevo**: logo + 3–4 nejdůležitější sekce (Dashboard, Klienti, Statistiky)
- **Vpravo**: user menu (jméno + dropdown s Účtem, Štítky, Daty, Nápovědou, Odhlášením)
- **`⋯` overflow menu** je jen pro odznaky, helpdesk, change log — věci, které vidíš jen občas

**Proč ne sidebar:** Sidebar má smysl pro **hluboce hierarchické admin tooly** (Grafana, AWS), ne pro produktivní aplikace pro koncové uživatele. DeePsy má jen 7–8 top-level sekcí — ty se vejdou do horní lišty bez problémů.

---

## 3. Úroveň 2 — Klient

### 3.1 Co je v ní

Vše, co se týká **jednoho konkrétního klienta**: jeho data, epizody, sezení, dotazníky, AI poznámky, nastavení sdílení s kolegy.

### 3.2 Navigace na úrovni 2

**Top nav zůstává nahoře** (kontext, kde jsi v aplikaci). Pod ním:

1. **Sticky breadcrumb řádek** — krátká cesta zpět + globální akce na klientovi
2. **Page header** — jméno klienta + status + meta (od kdy, počet sezení)
3. **Tab navigace** — 5 tabů s obsahem klienta

```
┌──────────────────────────────────────────────────────────────────────┐
│ DeePsy  |  Dashboard   Klienti   Statistiky        Jan N. ▾   ⋯     │
├──────────────────────────────────────────────────────────────────────┤
│ ← Klienti  /  Petr Novák                                       ⋯    │  ← breadcrumb + akce
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│ Petr Novák                                                            │
│ Aktivní · od 12. 1. 2026 · 8 sezení · ⓘ MKN-10: F32.1                 │
│                                                                       │
│ ─ Přehled  ·  Sezení  ·  Dotazníky  ·  AI poznámky  ·  Nastavení ─   │  ← tabs
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│ [Obsah aktivního tabu]                                               │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.3 Taby na úrovni 2

| Tab | Obsah | Mapuje na současné URL |
|---|---|---|
| **Přehled** | Souhrn klienta: aktivní epizoda, poslední sezení, dotazníky v posledních dnech, AI summary | `/clients/view/{id}` |
| **Sezení** | Seznam všech sezení klienta (napříč všemi epizodami), filtr podle data, statusu | (nové — agregace `/sessions/view/*` skrz epizody) |
| **Dotazníky** | Všechny dotazníky klienta s grafy průběhu | (část `/clients/view/{id}` + měřicí flow) |
| **AI poznámky** | Všechny vygenerované AI poznámky napříč sezeními | `/episodes/notes/{id}` |
| **Nastavení** | Editace klienta, sdílení s kolegy, archivace, smazání | `/clients/edit/{id}`, `/episodes/manageclients/{id}`, `/episodes/manageaccess/{id}` |

### 3.4 Kam zmizela "epizoda"?

V současné DeePsy je epizoda samostatný objekt — má své menu, své stránky, své sezení. To **zbytečně zvyšuje hierarchii** o jednu úroveň, kterou většina uživatelů nepotřebuje (klient má typicky 1 aktivní epizodu).

**Nové řešení:** Epizoda je **sekce uvnitř tabu "Přehled" klienta**. Ve většině případů uvidíš jen jednu (aktivní). Pokud má klient víc epizod (přišel po letech znovu), přepínáš mezi nimi **dropdownem v hlavičce** nebo **sub-tabem v "Přehled"**.

```
Tab "Přehled" obsahuje:
  ┌────────────────────────────────────────────────────────┐
  │ Aktivní epizoda  ▾  (jiných: 2 uzavřené)               │  ← přepínač
  │                                                         │
  │ Epizoda: "Po rozvodu" — od 12. 1. 2026, 8 sezení      │
  │ Cíl: ...                                                │
  │ Poslední sezení: 19. 5. 2026                           │
  │ [Akce: zaznamenat nové sezení / uzavřít epizodu]      │
  └────────────────────────────────────────────────────────┘
```

**Výsledek:** Uživatel se nemusí dívat "kam patří sezení — pod klienta nebo pod epizodu", protože epizoda je z jeho pohledu **metainfo o etapě**, ne samostatný objekt.

---

## 4. Úroveň 3 — Sezení

### 4.1 Co je v ní

Detaily **jednoho konkrétního sezení**: záznam, přepis, AI poznámka, dotazníky před/po, akce nad ním.

### 4.2 Navigace na úrovni 3

```
┌──────────────────────────────────────────────────────────────────────┐
│ DeePsy  |  Dashboard   Klienti   Statistiky        Jan N. ▾   ⋯     │
├──────────────────────────────────────────────────────────────────────┤
│ ← Klienti / Petr Novák / Sezení 23. 5. 2026                    ⋯    │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│ Sezení 23. 5. 2026                                                    │
│ 14:00, 50 min · ✓ Přepis hotový · ✓ AI poznámka schválená            │
│                                                                       │
│ ─ Přehled  ·  Nahrávka  ·  Přepis  ·  AI poznámka  ·  Dotazníky ─    │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│ [Obsah aktivního tabu]                                               │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.3 Taby na úrovni 3

| Tab | Obsah | Mapuje na současné URL |
|---|---|---|
| **Přehled** | Datum, čas, trvání, status, krátké AI summary | `/sessions/view/{id}` |
| **Nahrávka** | Audio player, waveform, možnost nahrát soubor | `/sessions/play/{id}`, `/sessions/upload/{id}` |
| **Přepis** | Text s timestampy, možnost editovat | (nové — vyňato z `view`) |
| **AI poznámka** | Vygenerované sekce, schvalování, editace | `/sessions/notes/{id}` |
| **Dotazníky** | Před-sezenový a po-sezenový dotazník | (vyňato z `view`) |

---

## 5. Řešení 4 typů duplicit menu

### 5.1 Top nav + sidebar se překrývají → **zrušit sidebar**

**Problém v současné DeePsy:** Některé stránky mají sidebar s odkazy na klienty/epizody/sezení a zároveň top nav. Uživatel nerozumí, kde je hlavní navigace.

**Řešení:** **Sidebar zrušit úplně.** Veškerá navigace přes:
- Top nav (úroveň 1)
- Taby (úroveň 2, 3)
- Breadcrumb (návrat o úroveň výš)
- Hlavní akce ("nové sezení") jako tlačítko v hlavičce nebo card v dashboardu

Sidebar přidává **kognitivní zátěž** — uživatel si musí pamatovat, "kde jsem to viděl, v topu nebo v boku?". Top-only navigace je jasnější.

### 5.2 Klient + sezení mají své taby → **jen jeden řádek tabů viditelný**

**Problém:** Když otevřeš sezení uvnitř klienta, vidíš dva pruhy tabů — klientovy (Přehled, Sezení, Dotazníky…) a sezení (Přehled, Nahrávka, Přepis…). Nevíš, kde jsi.

**Řešení:** Když jsi v úrovni 3 (sezení), **klientovy taby zmizí**. Místo nich je v breadcrumbu odkaz na klienta. Hlavička obsahuje sezenovy info (datum, trvání), taby pod ní jsou jen sezenovy.

```
Úroveň 2 (klient):                 Úroveň 3 (sezení):
─ Přehled · Sezení · Dotazníky ─   ← Klienti / Petr Novák / Sezení 23. 5.
                                   Sezení 23. 5. 2026 (header)
                                   ─ Přehled · Nahrávka · Přepis ─
```

Jeden řádek tabů na obrazovce v daný moment. Návrat zpět na klienta = klik na "Petr Novák" v breadcrumbu.

### 5.3 Akce na víc místech → **jedna `⋯` v hlavičce každého objektu**

**Problém:** Akce "smazat klienta" je v menu, v dropdownu detailu, ve formuláři pro editaci. Uživatel je nedohledá.

**Řešení:** Pro každý objekt (klient, sezení) je **jediné místo pro akce** — `⋯` dropdown vpravo nahoře v hlavičce / breadcrumbu objektu.

```
Příklad pro klienta:
─────────────────────────────────────────────────────
← Klienti / Petr Novák                          ⋯
                                                │
                                                ▾
                                          ┌──────────────────┐
                                          │ Editovat klienta │
                                          │ Sdílet s kolegy  │
                                          │ Archivovat       │
                                          │ Smazat...        │
                                          │ Exportovat data  │
                                          └──────────────────┘
```

**Hlavní akce** (nové sezení, nová epizoda) je primární tlačítko v hlavičce / na dashboardu, **destruktivní akce** jsou jen v `⋯` dropdownu s potvrzením.

### 5.4 Breadcrumb a hlavička duplikují info → **jasné rozdělení rolí**

**Problém:** Breadcrumb říká "Klienti / Petr Novák" a hned pod ním je nadpis "Petr Novák" — to stejné info dvakrát.

**Řešení:** **Rozdělit role:**

- **Breadcrumb** = **cesta zpět** (kde jsi v hierarchii, jak se vrátíš). Krátké, jen jména rodičovských úrovní.
  ```
  ← Klienti / Petr Novák
  ```
- **Page header** = **co je objekt** + **metainformace** (status, datum, čísla). Žádné opakování jména rodiče.
  ```
  Petr Novák
  Aktivní · od 12. 1. 2026 · 8 sezení · MKN-10: F32.1
  ```

Tj. breadcrumb je o **navigaci**, hlavička je o **objektu**. Žádná duplicita — každé říká něco jiného.

**Pozn. pro úroveň 3:** Breadcrumb je "Klienti / Petr Novák / Sezení 23. 5. 2026", hlavička je "Sezení 23. 5. 2026 — 14:00, 50 min, status…". Datum se opakuje (v cestě + v hlavičce), to je v pořádku — v breadcrumbu je to nutné pro orientaci, v hlavičce součást metainfo.

---

## 6. Mapování existujících rout na novou IA

Tabulka pro implementační fázi (Krok 2): kde se kdo přestěhuje.

| Současné URL | Nová IA | Poznámka |
|---|---|---|
| `/dashboard` | Úroveň 1 / Dashboard | Beze změn struktury |
| `/clients/list` | Úroveň 1 / Klienti | Beze změn |
| `/clients/edit` | Úroveň 1 / Klienti / `+ Nový klient` | Modal nebo full-page |
| `/clients/view/{id}` | Úroveň 2 / Klient / Tab "Přehled" | Vstup do úrovně 2 |
| `/clients/edit/{id}` | Úroveň 2 / Klient / Tab "Nastavení" | Sekce v Nastavení |
| `/episodes/list` | **Zrušit** | Klienti mají epizody přímo, žádný globální list |
| `/episodes/list/inactive` | **Zrušit** | Filtr v Klientech místo toho |
| `/episodes/edit` | Úroveň 2 / Klient / Přehled — `+ Nová epizoda` | Tlačítko, ne samostatná stránka |
| `/episodes/view/{id}` | **Zrušit jako samostatnou** | Sekce v Tab "Přehled" klienta |
| `/episodes/manageclients/{id}` | Úroveň 2 / Klient / Tab "Nastavení" | Podčást |
| `/episodes/manageaccess/{id}` | Úroveň 2 / Klient / Tab "Nastavení" | Podčást |
| `/episodes/notes/{id}` | Úroveň 2 / Klient / Tab "AI poznámky" | Agregace |
| `/sessions/new` | Akce v hlavičce klienta (Úroveň 2) | Tlačítko "+ Nové sezení" |
| `/sessions/view/{id}` | Úroveň 3 / Sezení / Tab "Přehled" | Vstup do úrovně 3 |
| `/sessions/edit/{id}` | `⋯` v hlavičce sezení | Action, ne tab |
| `/sessions/manageclients/{id}` | `⋯` v hlavičce sezení | Action |
| `/sessions/notes/{id}` | Úroveň 3 / Sezení / Tab "AI poznámka" | |
| `/sessions/upload/{id}` | Úroveň 3 / Sezení / Tab "Nahrávka" — `+ Nahrát soubor` | |
| `/sessions/play/{id}` | Úroveň 3 / Sezení / Tab "Nahrávka" | Default obsah tabu |
| `/labels`, `/badges` | Úroveň 1 / User menu (`Jan N. ▾`) | Méně časté → schovat do user menu |
| `/indivstats` | Úroveň 1 / Statistiky | Beze změn |
| `/data` | Úroveň 1 / User menu | Méně časté |
| `/account/*` | Úroveň 1 / User menu | Beze změn |
| `/guide`, `/dashboard/helpdesk` | Úroveň 1 / `⋯` | Méně časté |

---

## 7. Vizuální principy (krátce)

- **Žádný sidebar.**
- **Top nav 64px**, sticky, světlé pozadí.
- **Breadcrumb 40px**, sticky pod top nav (úroveň 2 a 3).
- **Page header 80–120px**, žádné sticky (scrollne s obsahem).
- **Tab nav 48px**, sticky pod page headerem.
- **`⋯` overflow menu** vpravo v breadcrumbu a v page headeru — všechny "ne-primární" akce.
- **Primární akce** = jedno barevné tlačítko v page headeru (Aktualizovat klienta / Nahrát sezení / Schválit AI poznámku).
- **Destruktivní akce** vždy přes `⋯` + confirmation dialog (žádné rychlé smazání).
- **Mobil:** Top nav se sbalí do `☰` hamburgeru, breadcrumb zkrátí (jen poslední 2 položky), taby horizontálně scrollovatelné.

---

## 8. Reference

- HTML mockupy implementující tuto IA: tento prototyp
- Detail Kroku 1 (v0.app — alternativa k mockupům): návod ke v0.app (v privátním repu monitor-notes)
- Rozcestník: rozcestník redesignu (v privátním repu monitor-notes)

## 9. Changelog

- **2026-05-24** — Verze 1.0. Vytvořeno jako podklad pro tento prototyp.
