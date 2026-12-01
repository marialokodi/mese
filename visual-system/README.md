# MESE – Vizuális rendszer (Visual System)

> Verzió: **v0.2 (folyamatban)** · Az art direction és a színrendszer jóváhagyva; a többi szabály a 2. lépés következő köreiben készül.

Ez a mappa a Mese alkalmazás illusztrációs világának központi, írásos szabályrendszere. Célja, hogy bármikor, bármelyik AI-eszközzel új, a Mese arculatához illeszkedő illusztráció készülhessen anélkül, hogy minden alkalommal újra kellene fogalmazni a stílust.

**Stílusirány:** *Modern Folk Cartoon* – flat vector egyszerűség + modern cartoon karakteresség + finom magyar népmesei motívumok.

---

## 1. Hogyan működik a rendszer?

A rendszer négy rétegből áll:

| Réteg | Hol? | Mit tartalmaz? | Ki használja? |
|---|---|---|---|
| **Tokenek** | `tokens.yaml` | Színek, arányszámok – gépi pontossággal | Ember, AI, Figma (kézi szinkron) |
| **Szabályok** | `rules/*.md` | Hogyan néz ki egy karakter, háttér, tárgy, térkép | Ember és AI |
| **Referenciák** | `references/` | Jóváhagyott képek + leírásuk | Recraft (stílus), ember, AI (ellenőrzés) |
| **Munkafolyamat** | `SKILL.md`, `prompts/`, `tools/`, `quality-checklist.md` | Hogyan készüljön és ellenőrizzük a képet | Elsősorban AI |

**A legfontosabb felismerés:** a képgenerátorok (pl. Recraft) a *stílust a referenciaképekből* tanulják meg, a *szövegből a tartalmat*. Ezért a szabályrendszer két kimenetet állít elő:

1. **Kurált referenciakép-készleteket** (`references/style-sets/`) – ebből készülnek a Recraft-stílusok.
2. **Rövid, sablonos promptokat** (`prompts/`) – ezek írják le, *mi* legyen a képen.

A hosszú szabálydokumentumokat nem a képgenerátor olvassa, hanem egy szöveges AI (Claude, ChatGPT), amely a `SKILL.md` alapján ezekből rövid, pontos promptot és ellenőrzést készít.

## 2. Rögzített döntések (v0.1)

| Téma | Döntés |
|---|---|
| Gyerekkarakter v1 | Csak **fiú / lány** választható. Haj-, szem-, ruhatestreszabás későbbi verzióban. |
| Karakterkor | **5–7 évesnek** tűnjön (közönség: 3–10 év), fej–test arány kb. **1:3**. |
| Formátum | Elsődlegesen **SVG / vektor**; generálás után Figmában tisztítás. |
| Előállítás | Minden illusztráció **előre készül, kézzel válogatva**. Nincs futásidejű generálás. |
| Jelenetek | **Rétegekből** épülnek: háttér + karakterpóz + tárgyak külön, közös lépték/horizont/fényirány szerint. |
| Recraft-stílusok | **Asset-típusonként külön**: karakter, háttér, tárgy, térkép. |
| Referenciák forrása | AI-val generált, válogatott és Figmában javított képek; az első kör **Recraft V4 Vector + ChatGPT** párhuzamosan. |
| Jóváhagyás | AI előszűr (checklist alapján), **a végső döntés a designeré**. |
| Térkép | A v1 része, saját szabályokkal és stílussal. |
| Nyelv | Szabályok és promptok **angolul** (AI-kompatibilitás), ez a README magyarul. |

## 3. Szabálykategóriák

Minden szabály a három kategória egyikébe tartozik, és egyedi azonosítót kap (pl. `CHR-03`):

- **FIX** – nem változhat (arányok, formavilág, kontúr, alapstílus).
- **FLEXIBLE** – meghatározott keretek között változhat (színkombinációk, ruházat, dekor).
- **CREATIVE** – szabad, ha a FIX szabályokat nem sérti (apró mesei részletek).

Azonosító-előtagok: `ART` art direction · `COL` szín · `SHP` forma/arány · `CHR` karakter · `BG` háttér · `OBJ` tárgy · `MAP` térkép · `CMP` kompozíció/rétegezés.

## 4. Mappastruktúra

```
visual-system/
├── README.md               ← ez a fájl
├── CHANGELOG.md            ← stílusverziók
├── SKILL.md                ← AI-munkafolyamat (EN)
├── tokens.yaml             ← színek, arányok (source of truth)
├── quality-checklist.md    ← ellenőrzőlista szabály-ID-kkel
├── rules/                  ← vizuális szabályok (EN)
├── prompts/                ← promptsablonok (EN)
├── tools/                  ← eszközspecifikus tudnivalók (Recraft, ChatGPT, …)
└── references/             ← képek: candidates → approved/rejected → style-sets
```

## 5. Munkafolyamat röviden

1. **Feladat:** pl. „kell egy folyóparti háttér”.
2. **Prompt:** egy AI (Claude/ChatGPT) a `SKILL.md` szerint elolvassa a vonatkozó szabályokat, és a `prompts/` sablonból megírja a promptot.
3. **Generálás:** Recraftban a megfelelő típusú stílussal (pl. *Mese – Background v1*), V4 Styles Vector modellel. Részletek: `tools/recraft.md`.
4. **Előszűrés:** az AI a `quality-checklist.md` alapján pontozza a képet, és megnevezi a sérült szabályokat.
5. **Döntés:** a designer jóváhagyja vagy elveti → `references/approved/` vagy `rejected/`, sidecar leírással.
6. **Tanulás:** ha sok kép ugyanazt a hibát mutatja, a szabályt vagy a style-setet frissítjük → új verzió a `CHANGELOG.md`-ben.

## 6. Verziózás

- A rendszer szemantikus verziót használ: **MAJOR** = stílusváltás (régi assetek nem illeszkednek), **MINOR** = új szabály / új asset-típus / új style-set, **PATCH** = pontosítás.
- Minden Recraft-stílus neve tartalmazza a style-set verzióját (pl. `Mese – Character v1`).
- Minden jóváhagyott kép sidecar fájlja rögzíti, melyik verzióval készült.

## 7. Ütemterv

- **1. lépés – Architektúra** ✅ (ez a verzió)
- **2. lépés – Szabályok:** 🟡 art direction ✅, színrendszer ✅; következik: formavilág, karakter, háttér, tárgy, térkép, kompozíció, style block. Részletek: art direction, paletta finomítása, arányok, karakter, háttér, tárgy, térkép, kompozíció, tiltások, promptsablonok.
- **3. lépés – Teszt:** stílus nélküli kezdő generálás két eszközzel → válogatás → 4 Recraft-stílus → tesztképek (fiú, lány, erdő, kastély, tárgy, térképrészlet) → finomítás.
