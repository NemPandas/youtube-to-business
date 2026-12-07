# Alapstílus: blur háttér, középső videó, alsó felirat

A felhasználó képi mintája alapján ez a business-podcast klipek alapértelmezett megjelenése. A referencia elrendezését kövesd üzleti podcastanyaggal; a játékot, böngészőkeretet, reakciógombokat, számlálókat és platformfelületet ne másold bele az exportba.

## Kompozíció 1080×1920 vásznon

- **Háttér:** ugyanaz a videó, ugyanazzal a vágással és időzítéssel, arányosan felnagyítva a teljes vászon kitöltésére, középre vágva, erősen elmosva. Kezdőérték: Gaussian blur sigma 35–55 kimeneti pixelen; sötétítés 20–30% fekete réteggel. Maradjon érzékelhető a forrás színvilága, de ne legyen zavaróan felismerhető a nagyított arc vagy szöveg.
- **Éles középső kép:** vízszintesen és függőlegesen középre igazított eredeti podcastvideó, képaránytartó contain illesztéssel legfeljebb 1080×720-as területbe. 16:9 forrásnál 1080×608 körüli méret és y≈656 felső él adódik; a kerekítés legyen kodekbarát. Ne nyújtsd a képet, és ne vágd le a beszélők arcát. Más képaránynál a keretbe arányosan illeszd, a szabad területen a blur háttér látszódjon. Az előtér maradjon éles, teljesen fedő, díszkeret nélkül.
- **Felirat:** a középső kép alatti háttéren, alapból x=540, y=1540 körüli középponttal. A szövegdoboz maradjon x=100…940 és y=1400…1660 között. A középső kép alja és a szöveg között maradjon legalább 90 px. A platform kezelőelemeihez szükség esetén igazítsd beljebb, de maradjon a kép alatt.
- A felső blur terület alapból üres. Külön cím vagy hook is az alsó szövegterületre kerüljön; az első másodpercekben ne legyen egymásra rakott hook és beszédfelirat.

## Tipográfia és időzítés

Használj nagybetűs, erős, tömör sans-serif betűt: elérhető Montserrat ExtraBold, Anton vagy Arial Bold megfelelő lehet. Ellenőrizd a tényleges fontot és az ékezetes karaktereket; ne hagyatkozz észrevétlen helyettesítésre. Kiinduló méret 68–76 px 1080-as vászonszélességnél, 6–8 px fekete kontúr és visszafogott 2–3 px árnyék. Fehér alapszín `#FFFFFF`, sárga kiemelés `#FFE600`, fekete kontúr `#000000`.

Egy időzített egység általában 2–5 szó, egy sorban; csak szükség esetén két sor. Egy fontos szó legyen sárga az adott egységben, a többi fehér. A kiemelés kövesse a beszéd értelmét; szószintű animációnál csak megbízható szóidőzítéssel léptesd. Szóidőzítés nélkül mondatrészszintű kiemelést használj, ne találj ki pontosságot. Hosszú szövegnél inkább bontsd új egységre, mint olvashatatlanul kicsinyítsd. Az idézet helyesírását és a tulajdonneveket a külön SRT őrizze meg normál írásmóddal.

Nem szükséges pattogó animáció, állandó zoom vagy villogás. A tiszta középső kép és az alsó szöveg adja a hierarchiát. A hook szerkesztett szöveg; az időzített beszédfelirat maradjon forráshű, ne keverd össze a kettőt.

## Megvalósítás és átadás

FFmpegben a már megvágott videót oszd két ágra: háttérhez aránytartó cover scale → crop 1080×1920 → blur → sötétítés; előtérhez aránytartó contain scale a 1080×720-as keretbe. A két ágat középre overlay-eld, a feliratot utoljára égesd a teljes kompozícióra. A videó és a háttér azonos PTS-kezdést kapjon. Az eredeti hangból csak egy példány maradjon.

ASS esetén a PlayResX=1080 és PlayResY=1920 koordinátákon pozicionálj, explicit fonttal, kontúrral és színváltásokkal; a formázási tagek ne jelenjenek meg szó szerinti szövegként. Az SRT önmagában nem tárolja megbízhatóan ezt a stílust. Add át az MP4 és SRT mellé az ASS-t vagy a szerkeszthető feliratsávot is.

Meglévő projektbeállítás vagy renderelő esetén vizsgáld meg a tényleges elrendezést: a régi teljes képernyős arckivágást és alsó sima feliratot váltsa ez a kompozíció. Más formátum csak kifejezett felhasználói vagy kampányigényre írja felül az alapstílust.

## Vizuális ellenőrzés tényleges exportnál

Nézd meg az elejét, közepét, végét és minden képváltást, valamint a leghosszabb felirategységet és legalább egy sárga kiemelést. Ellenőrizd, hogy a háttér mindenütt kitölt, a középső kép éles és torzítatlan, a felirat a kép alatt marad, nincs levágás vagy platformfelülettel ütközés, a betű és kontúr jól olvasható. Mozgásban is ellenőrizd a háttér és előtér szinkronját, a felirat időzítését és a villogásmentességet. Kizárólag skillutasítás szerkesztésekor ne állítsd, hogy tényleges videóexportot ellenőriztél.
