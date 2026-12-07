# A 16 munkamód

## setup

Ellenőrizd a Python, FFmpeg/ffprobe, yt-dlp és elérhető átíró eszköz jelenlétét, verzióját. Meglévő helyi vagy kapcsolt videóvágó is használható. Hiányzó eszközt a támogatott telepítési móddal telepíts, ha a kérés ezt lefedi; kerüld a globális konfiguráció indokolatlan átírását, Pythonhoz előny a projekt virtuális környezete. Átíró modell letöltése előtt ellenőrizd a tárhelyet és a futtatási lehetőséget. Fizetős API ne legyen rejtett alapfüggőség.

Hozd létre az entrypoint munkamappáit. Rögzítsd a választott nyelvet, 30 mp-es célt, képarányt és rendelkezésre álló eszközöket projektkonfigurációban. Jelentsd külön a kész és hiányzó képességeket; eszköztelepítést ne állíts ellenőrzés nélkül sikeresnek.

## campaign-finder

Keress aktuális business/AI/startup/fintech podcastklip-kampányokat. Kampányonként: közvetlen forráslink, ellenőrzési dátum, aktív státusz, engedélyezett tartalom, platform, ország/nyelv, díjazás egysége és pénzneme, minimumküszöb, plafon, határidő, jóváhagyás, kizárások, kifizetési feltételek. Válaszd külön a garantált díjat és megtekintéshez vagy elfogadáshoz kötött összeget. Hiányzó feltétel maradjon ismeretlen. Találat nélkül ezt mondd, ne pótold általános partnerprogrammal. Ne jelentkezz a felhasználó nevében külön kérés nélkül.

## trend-radar

Alapértelmezett keresési ablak: utolsó 7 nap, szükség esetén külön jelölt 30 napos kiegészítés. Eredeti epizódokat keress, a people.md alapján. Rangsor: megtekintés / megjelenés óta eltelt óra; számításhoz legyen pontos feltöltési idő és ugyanakkor lekért nézettség. Csak napra ismert dátumnál becslést vagy rangsorból kizárást jelölj. Egy óránál fiatalabb videót külön jelölj instabil mintaként.

Mutasd az epizódot, beszélőt, URL-t, dátumot, lekérés időpontját, megtekintést, kort órában, átlagos megtekintés/órát és a klippotenciált. Ez élettartam-átlag, nem aktuális növekedési sebesség. Valós sebességet csak két időbélyeges mérés különbségéből számolj. Ismeretlen nézettségből ne készíts rangszámot.

## stream-finder

Keress ténylegesen élő üzleti interjúkat, vállalkozói Q&A-kat és releváns konferenciabeszélgetéseket. Listázd a forrást, címet, résztvevőket, nyelvet, élő státuszt, látható egyidejű nézőszámot és lekérési időt. Előre bejelentett premiert és visszajátszást különíts el. Rejtett nézőszámot ne becsülj tényként.

## moment-finder

Használj időzített leiratot és ahol elérhető, tényleges videó/hangellenőrzést. A hangerő, nevetés és chat reakció csak kiegészítő jel: az üzleti tanulság fontosabb. Alapból öt jelöltet adj: forráskezdés, forrásvég, hossz, beszélő, rövid tartalom, szó szerinti ellenőrzött nyitómondat, hookötlet, miért érthető önállóan, szükséges kontextus.

Értékeld 0–5 között a nyitás erejét, konkrétságot, önálló érthetőséget és lezárást. Az érték szerkesztői becslés, nem virálisságígéret. Elsődlegesen 25–35 mp-es természetes részletet keress; pontosan 30 mp-es exportnál mondathatárt őrző vágást vagy szükséges semleges végkártyát használj. Ne gyorsíts értelmetlenné és ne szakíts félbe állítást a hossz kedvéért.

## live-mode

Indulás előtt legyen ismert a stream, a figyelés/rögzítés időtartama, tárhelykeret és leállási feltétel. Ha nincs időtartam, ezt tisztázd a felhasználóval. Használj gördülő puffert, ha a helyi eszközök lehetővé teszik. Alap chatjel: 10 másodperces üzenetszám legalább háromszorosa az előző öt perc átlagának, legalább tíz üzenettel és bemelegedési idő után. A küszöb szerkeszthető heurisztika.

Jelölj 20 mp-et a kiugrás előtt és 10 mp-et utána; az átfedő jelölteket vond össze. Utána a moment-finder vizsgálja a tartalmat. Chat nélkül csak rendelkezésre álló hang/átirat jeleket használj és ezt jelezd. A puffer tartalmazzon visszaállítható forrásidőt; kiesést naplózz. Ne ígérj folyamatos háttérfigyelést tényleges futó folyamat nélkül. A munkamenet végén állítsd le az elindított rögzítést.

## podcast-reaction

Használd a [visual-style.md](visual-style.md) alapstílusát: az eredeti podcastkép maradjon élesen, eredeti képaránnyal a vászon közepén, mögötte ugyanannak a pillanatnak nagyított, elmosott változata, alatta kiemelt felirat. Két beszélőt tartalmazó eredeti képet őrizz meg; ne válts automatikusan arc + B-roll vagy osztott képernyős kompozícióra. Eltérő elrendezést a felhasználó külön kérése indokolhat. Ne adj hozzá kitalált reakciót vagy félrevezető, másik időből vett válaszarcot.

## clip-cutter

Ellenőrizd a bemenetet ffprobe-bal vagy a szerkesztő médiaadataival. A megadott időkódból vágj, pontos vágásnál újrakódolással; kulcsképkockához kötött másolás ne okozzon pontatlan kezdést. Kimenet: MP4, H.264, yuv420p, AAC, 1080×1920, 30 fps, cél 30,0 mp. Eltérő kampányspecifikáció elsőbbséget élvez.

Komponáld a videót a [visual-style.md](visual-style.md) szerint. Készíts ellenőrzött, időzített SRT-t és a színezést, kontúrt és pozíciót megőrző ASS-feliratot vagy egyenértékű szerkesztői feliratsávot. A beégetett felirat a középső kép alatti elmosott területre kerüljön. Egyszerre 2–5 szó, legfeljebb két rövid sor; a lényegi szó sárga, a többi fehér, vastag fekete kontúrral. Végső elhelyezést célplatform-előnézettel ellenőrizd. Ne találj ki érthetetlen szavakat; neveket, pénzösszegeket és tagadásokat ellenőrizd a hanggal.

Hangcél alapesetben −14 LUFS integrált és legfeljebb −1 dBTP, lehetőleg kétmenetes méréssel/normalizálással. Kerüld a beszédet elfedő zenét. Nézd meg az elejét, végét, képkivágást, felirat-időzítést és hallgasd végig a rövid exportot. Add át az MP4-et, SRT-t és forrásmetaadatot. Sikertelen vagy csak tervezett exportot ne nevezz kész videónak.

## hook-writer

Adj három, alapból 4–9 szavas nyitófeliratot: konkrét tanulság, kíváncsiság, az elhangzottakból levezethető meglepő állítás. Mindegyikhez rövid indok és ajánlott változat. Ne használj kitalált bevételi ígéretet vagy hamis idézőjelet. A szerkesztett cím ne tűnjön szó szerinti idézetnek. A hook ne tartson tovább a szükséges 1–2 mp-nél, és ne helyettesítse a tartalmat.

## rule-check

Adj PASS / FAIL / UNKNOWN státuszt követelményenként, tényleges bizonyítékkal. Vizsgáld a hosszúságot, felbontást, képarányt, kodeket, fps-t, hangot, feliratot, képkivágást és kampányelőírásokat. Ellenőrizd a [visual-style.md](visual-style.md) stílusát is: teljes blur háttér, középső éles és torzítatlan kép, kép alatti fehér/sárga felirat fekete kontúrral, helyes időzítés és margók. A pontos 30 mp alapértelmezett technikai toleranciája egy kimeneti képkocka; kampánytolerancia ezt felülírhatja.

Ellenőrizd a beszélőazonosságot, idézetet, szükséges kontextust, forrást és ismert felhasználási feltételeket. A hiányzó engedély vagy ismeretlen kampányszabály UNKNOWN, nem PASS. A technikai megfelelés különüljön el a publikálásra alkalmasságtól. Adj konkrét javítási listát; eredményt ne ígérj platform vagy jogtulajdonos nevében.

## multilang

Fordítsd az ellenőrzött feliratot és mindhárom hookot a kért nyelvekre. Őrizd meg a számokat, neveket, bizonytalanságot és szakmai jelentést. A sorhosszt és olvasási időt igazítsd az időzítéshez. Nyelvenként külön SRT és hookfájl; videóexportot akkor készíts, ha ezt a kérés magában foglalja. Alapból az eredeti hang marad, szinkront ne feltételezz.

## questions-to-posts

Valós kommentekből vagy megadott kérdésekből képezz témacsoportokat. Jelöld az előfordulást, adatforrást és mintaméretet. Adj posztonként kérdést, 30 mp-es válaszvázlatot, hookot, szükséges bizonyítékot és releváns epizódot, ha van. Kitalált kérdést ötletként jelölj, ne nézői kutatási eredményként.

## insights-library

Vezess kereshető CSV/JSON gyűjteményt: téma, beszélő, állítás vagy tanulság, pontos idézet ha ellenőrzött, epizód és dátum, URL, időkód, kontextus, ellenőrzési státusz, kapcsolódó klip. Címkék például árazás, értékesítés, versenyelőny, AI, vezetés, hibák, tőkeallokáció. Azonos forrást és részletet ne duplikálj. Az anekdota ne váljon bizonyított általános szabállyá.

## quote-cards

A játékos cheat-codes megfelelője ellenőrzött üzleti idézet és rövid tanulság. Alapból négy lap: nyitóállítás, ellenőrzött idézet, kontextus/példa, tanulság és forrás. Az idézet legyen szó szerinti és visszakereshető. Fordítást jelölj fordításként; parafrázist ne tegyél idézőjelbe. Képalkotó vagy prezentációs eszközzel készíts tényleges lapokat, ha exportot kérnek; puszta szövegvázlatot vázlatként adj át.

## playbook

Alapból napi három poszt: egy gyakorlati vállalkozói tanulság, egy AI/technológiai üzleti gondolat, egy stratégiai történet vagy hiba. Ez szerkesztési kiindulópont, a rendelkezésre álló jó forrásokhoz és eredményekhez igazítsd. Minden tételhez forrás vagy kutatási feladat, beszélő, téma, hook, készültség és következő művelet. Posztidőket csak felhasználói adatok alapján optimalizáltnak nevezz. A terv nem publikálási vagy ütemezési engedély.

## learning-loop

Kérj vagy olvass valós platformadatot: megjelenés, platform, hossz, téma, beszélő, hook, megtekintés, megfigyelési ablak, átlagos nézési idő, végignézés, megosztás, mentés, követőváltozás, ha elérhető. A hiányzó metrika ne legyen nulla. Az eltérő korú és platformú posztokat külön kezeld; az átlagos nézési idő / hossz arány újrajátszás miatt 100% fölé mehet.

Hasonlíts témákat és hookokat elegendő mintával; kevés adatnál hipotézist adj, ne bizonyosságot. Javasolj 2–3 következő kísérletet, kísérletenként egy fő változóval, mérőszámmal és összevethető mérési ablakkal. Ne következtess okságra egyetlen kiugró videóból. Az eredményeket helyi analytics/ állományban őrizd meg; külső fiókot csak engedélyezett kapcsolaton módosíts.
