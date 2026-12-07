---
name: business-podcast
description: Üzleti podcastokból és interjúkból 30 másodperces Shorts, Reels és TikTok klipek kutatása, kiválasztása, vágása, feliratozása és teljesítményértékelése. Használd business podcast tartalomoldal indításához, fizetős klipkampányokhoz vagy a csomag 16 munkamódjához.
---

# Business podcast → 30 másodperces videó

A projekt célja üzleti interjúk önmagukban érthető, figyelemfelkeltő részleteinek feldolgozása. Alapértelmezés: 30 mp, 9:16, 1080×1920, angol eredeti hang és angol felirat. A felhasználóval magyarul kommunikálj; a kért nyelv és formátum felülírja az alapértékeket.

Alapértelmezett vizuális stílus: a forrásvideóból képzett, teljes vásznat kitöltő elmosott háttér; középen éles, eredeti képarányú podcastvideó; alatta nagy, vastag fehér felirat fekete kontúrral és sárga szókiemeléssel. Vágás, feliratozás, fordított export és vizuális ellenőrzés előtt olvasd el a [references/visual-style.md](references/visual-style.md) specifikációt. Ez a projekt alapstílusa a korábbi arc + kiegészítő kép elrendezés helyett.

A munkamódok részletei: [references/workflows.md](references/workflows.md). Csak a feladathoz szükséges részeket olvasd. Kutatásnál a [references/people.md](references/people.md) adja a kiinduló személyeket és témákat.

## Munkamódok

| Mód | Feladat |
| --- | --- |
| setup | Helyi eszközök és munkamappák beállítása |
| campaign-finder | Mások tartalmának klipeléséért fizető üzleti kampányok keresése |
| trend-radar | Friss üzleti podcastok rangsorolása átlagos megtekintés/óra alapján |
| stream-finder | Aktuális üzleti élő adások keresése nézőszám szerint |
| moment-finder | Hosszú interjúból önálló, 30 mp-es részletek kiválasztása |
| live-mode | Élő adás időben korlátozott rögzítése és klipjelöltek képzése |
| podcast-reaction | Középre helyezett éles podcastvideó, blur háttér és alsó kiemelt felirat |
| clip-cutter | Álló videó vágása, feliratozása és hangrendezése |
| hook-writer | Három rövid, forráshű nyitófelirat |
| rule-check | Technikai, kampány- és tartalmi ellenőrzés |
| multilang | Feliratok és nyitószövegek többnyelvű változatai |
| questions-to-posts | Nézői kérdésekből útmutató-posztötletek |
| insights-library | Üzleti tanulságok, stratégiák és példák forrásolt nyilvántartása |
| quote-cards | Ellenőrzött idézetekből lapozható poszt |
| playbook | Napi tartalomkészítési és publikálási terv |
| learning-loop | Valós eredményekből következő tartalomkísérletek |

A GTA-csomagból átvett nevek esetén a twitch-reaction jelentése podcast-reaction, secrets-map jelentése insights-library, cheat-codes jelentése quote-cards. Ezek itt munkamódok, nem külön telepített skillek.

## Közös működés

- Ha videólinket kapsz és klipet kérnek, haladj a forrásellenőrzés → moment-finder → hook-writer → clip-cutter → rule-check útvonalon. Valós exportot adj, ha a forrás és az eszközök rendelkezésre állnak. Ha csak leirat van, időbélyeges vágási tervet adj, és pontosan nevezd meg, mi hiányzik a videóhoz.
- Egy klip egy gondolatot vigyen végig: erős első 1–2 mp, rövid kontextus, konkrét tanulság vagy lezárás. Előny a számszerű példa, döntési helyzet, meglepő magyarázat, tanulságos hiba; a híres név önmagában nem elég.
- Az idézetet, véleményt, előrejelzést és ellenőrzött tényt különböztesd meg. Ne találj ki mondatot, időkódot, nézettséget, kampányfeltételt vagy teljesítményt. Ne változtasd meg vágással a beszélő álláspontját, és ne hagyd le a jelentést módosító feltételt vagy tagadást.
- Friss kampány, trend, élő adás, tisztség vagy pénzügyi állítás ellenőrzéséhez használj aktuális webes forrásokat. Az elhangzott történelmi állítást az epizód dátumával kezeld; ne tüntesd fel mai tényként.
- Minden kliphez őrizd meg a forrás URL-jét vagy helyi fájlját, epizódcímet, beszélőt, megjelenési dátumot, kezdő és záró időkódot, ellenőrzési időt, felhasználási jog és kampány státuszát. Az ismeretlen adat legyen ismeretlen.
- A nyilvános videó vagy forrásmegjelölés nem bizonyít újraközlési engedélyt. Kampánynál ellenőrizd az engedélyezett forrást, platformot és szerkesztést. Ismeretlen jogállást jelöld; ne állítsd, hogy 30 mp automatikusan szabadon felhasználható.
- Költséges szolgáltatást, hangklónozást és publikálást csak az adott feladatra vonatkozó felhasználói felhatalmazás alapján használj. A munkamód neve nem engedély posztolásra vagy végtelen háttérfigyelésre.

## Projektadatok

A munkafájlok az aktuális projektben legyenek: `sources/`, `transcripts/`, `candidates/`, `clips/`, `subtitles/`, `exports/`, `campaigns/`, `analytics/`, `library/`. A `setup` hozza létre, amikor szükséges; meglévő fájlt ne írj felül indokolatlanul.

Klipazonosító: beszélő-rövidtéma-forráskezdőidő. Mellé JSON vagy CSV metaadat: `id`, `source`, `episode_date`, `speaker`, `start_seconds`, `end_seconds`, `language`, `hook`, `rights_status`, `campaign`, `export_path`, `review_status`.

## Példakérések

- „Keress friss Sam Altman és Alex Hormozi podcastokat 30 mp-es klipekhez.”
- „Ebből az interjúból készíts öt klipjelöltet, majd vágd meg a legerősebbet.”
- „Készíts 30 mp-es angol feliratos Reelt, három hookváltozattal.”
- „Tervezz napi három business posztot.”
- „Ezek az eredményeim: milyen témákat és nyitásokat folytassak?”
