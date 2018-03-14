2.	Követelmény, projekt, funkcionalitás
2.1	Bevezetés
2.1.1  Cél
A projekt definiálása, és a fejlesztési folyamat pontos leírása. Ezek alapján a projektnek jól követhetőnek és érthetőnek kell lennie, és ezekből kifolyólag a dokumentációtól eltérni nem lehet tőle.
 2.1.2  Szakterület
Mivel ez egy játék szoftver lesz, ezért ez nem egy szakterületen használható szoftver, hanem, mint minden játéknak, ennek is a célja a szórakoztatás lesz, így ez egy általánosabb, szórakoztatásra felhasznált szoftver lesz.Ez egy gondolkodtató játék, tehát azoknak ajánlott, akik szeretik a stratégiai jellegű kihívásokat.
2.1.3  Definíciók, rövidítések
Szoftver - A szoftver alatt a legszűkebb értelemben elektronikus adatfeldolgozó berendezések memóriájában elhelyezkedő, azokat működtető programokat értünk. 
Use-Case - A program futásakor bekövetkezhető esemény és annak végrehajtója. 
Játékmotor A videojáték-motor (vagy grafikus motor) egy úgynevezett belső mag egy videojátékban.Ez a motor adja az alapul szolgáló technológiát, így megkönnyíti a fejlesztést és gyakran ennek segítségével lehet futtatni a programot többfajta platformon is
Eclipse Java fejlesztő környezet
IntelliJ IDEA Java fejlesztő környezet
HSZK A Hallgatói Számítástechnikai Központ rövidítése
PC A személyi számítógép (Personal Computer) rövidítése
JRE8 A java futtató környezet 8-as verziója
Operációs rendszer Java támogatással Olyan operációs rendszer amely futtatni tudja a Java nyelven íródott programokat. 
(White)StarUML Modellező program
BaseCamp projekt menedzsment-hez használt platform
Git Egy verziókezelő rendszer
GitHub A Git verziókezelő rendszerre épülő internetes szolgáltatás.
account felhasználói fiók
háttértár A számítógépnek egy olyan tárhelye, ami a számítógép kikapcsolása után is megőrzi az adatokat
Egér beviteli eszköz
Monitor Kimeneti eszköz
Billentyűzet beviteli eszköz
Grafikus felület Egy olyan felület, ahol grafikusan látjuk megjelenítve az információt (pl látjuk hogy melyik mezőn helyezkedik el egy láda)
Pálya A Játéknak egy szintje.
2.1.4  Hivatkozások
Szoftver projekt laboratórium - https://www.iit.bme.hu/targyak/BMEVIIIAB02/
Szoftver definíciója - https://hu.wikipedia.org/wiki/Szoftver
Szakterület sokoban - https://hu.wikipedia.org/wiki/Sz%C3%B3koban
2.1.5  
Összefoglalás
•	Áttekintés: Nagy vonalakban bemutatja a szoftvert.
•	Követelmények: A szoftverrel kapcsolatos elvárt dolgok leírás, ezeknek a fejlesztés során meg kell felelni.
•	Use-case-ek
•	Szótár: A programban használatos fogalmak magyarázata.
•	Projekt terv
•	Napló
2.2	Áttekintés
2.2.1  Általános áttekintés
 
A szoftver fő működtető rendszere a játékmotor. Ez kapja meg a pályát, dolgozza fel a játékosok utasításait, rendelkezik a győztesek/vesztesekről, frissíti a ládák pozícióját, rögzíti a helyüket/eltünteti őket ha szükséges. Átadja a grafikus megjelenítőnek az ábrázolni kívánt tartalmat, illetve fogadja az azon keresztül a felhasználó által küldött parancsokat.
A grafikus felület kommunikál a felhasználóval és továbbítja a parancsokat a motornak.
Pályák alrendszer biztosítja a pálya fájlok kezelését, és ez felel egy adott pálya adatainak továbbításáért a játékmotor felé.
Hálózati követelmény nincs, mert teljesen lokális a játék. Adattárolási szempontból csak a minimális méretű pályák lesznek eltárolva.
2.2.2  Funkciók 
A szoftver egy raktáros, fejtörő játék, az úgynevezett Sokoban. A játékos egy felülnézetes pályán tud ládákat mozgatni. A lényeg, hogy a pályán elhelyezett ládákat a nekik megfelelő helyre mozgassák, ezzel pontokat gyűjtve a játékosnak.
Egy raktárépületben ládákat tárolnak, ezt a játék legalább egy pályára osztja. A raktárépület padlója négyzetekre van osztva, ezeken állnak a négyzetekkel megegyező alapterületű ládák (, tehát egy mezőn egy láda állhat), pályánként esetleg eltérő darabszámmal, pozicíóval. A ládák eltolhatók, de egy mozgatással mindig csak egy szomszédos négyzetre kerülhetnek, átlósan nem lehet mozgatni. Egyszerre több ládát lehet mozgatni, de csak tolni lehet, húzni nem. 
A raktárban többen dolgoznak, a játékosok őket irányítják. Egyszerre maximum négy fő játszhat. A játékosok a szomszédos mezőkre léphetnek, átlósan nem tudnak mozogni. Minden pályához előre meghatározott helyeken születnek meg a játékosok. A cél a ládák előírt helyre tologatása, amelyik játékos helyére tolta a ládát, az kapja meg érte a pontot. Az a játékos aki Egy négyzet elemen csak egy játékos tartózkodhat. A raktárnak falai és oszlopai is vannak, ezeken a ládák nem tolhatók át, és a játékosok sem sétálhatnak át rajtuk. A ládák egymást el tudják tolni, egy játékos több ládát is el tud tolni. Ha egy munkásra ládát tolunk, akkor a munkás automatikusan szomszédos négyzetre tolódik. Ha a munkás nem tud eltolódni mert fal, oszlop vagy másik láda van mögötte, a munkás meghal. A ládák nem nyomhatók össze.
A padlón egyes helyeken lyukak találhatók, amelyekre ládát tolva a láda leesik (eltűnik). Ha munkás lép rá vagy rajta tartózkodik, meghal. Némelyik lyuk csak akkor viselkedik lyukként, ha egy kapcsolón láda áll, egyébként padlónak tűnik, tehát az adott mezőn nem esik le a rajta álló láda vagy játékos. A kapcsolón ládának kell állnia, hogy kinyissa a lyukat, ha munkás áll a kapcsolóra, akkor nem kapcsol. Ha az adott kapcsolót aktiváljuk és az aktiválás időpontjában egy láda vagy játékos van a kapcsolóhoz tartozó mezőn, akkor leesnek a keletkező lyukon.
A pályákon nincsen kijárat, a játék véget ér, ha az összes láda a helyén van, vagy ha már nem lehet többet tolni, ha a játék véget ér, akkor a játékosnak lehetősége van újrakezdeni a pályát. Az nyer, aki ekkorra a legtöbb ládát a helyére tolta.
2.2.3  Felhasználók
A felhasználóknak nincs semmi előképzettsége, olyan emberek használják a szoftvert, akik szeretnének szórakozni. A játékszoftver használata nagyon hamar elsajátítható, így bárki számára élvezetes lehet.
2.2.4  Korlátozások
/***A szoftverre korlátozást jelent az, hogy csak az alap Java könyvtárakat használhatja, semmilyen más külső könyvtárat nem használhat.***/ //nem feltétlen kell beleírni - Pacso
A java 8-as verziójával kell futnia a programnak. 
2.2.5  Feltételezések, kapcsolatok
Feladat kiírása: https://www.iit.bme.hu/targyak/BMEVIIIAB02/feladat
Sokoban leírása, történelme: https://hu.wikipedia.org/wiki/Sz%C3%B3koban 
2.3	Követelmények
2.3.1  Funkcionális követelmények
Azonosító	Leírás	Ellenőrzés	Prioritás	Forrás	Use-case	Komment
1.1	 A játékos tud a pálya mezőin mozogni	 bemutatás	alapvető	megrendelő	Munkás mozgatása	 
1.2	Egyszerre maximum 4 fő játszhat	bemutatás	alapvető	csapat		
1.3	A játékosok a szomszédos mezőkre léphetnek	bemutatás	alapvető	csapat	Munkás mozgatása	
1.4	A játékosok nem tudnak átlósan mozogni	bemutatás	alapvető	csapat	Munkás mozgatása	
1.5	A játékosok minden pályán meghatározott helyre születnek	bemutatás	alapvető	csapat	Új játék indítása	
1.6	A játékos tud ládákat mozgatni	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.7	A célba ért ládák után a játékos pontot kap	bemutatás	alapvető	csapat	Láda mozgatása	
1.8	A pályán ládák vannak.	bemutatás	alapvető	megrendelő	Új játék indítása	
1.9	A játékot el lehet indítani 	bemutatás	alapvető	megrendelő	Új játék indítása	
1.10	A játékot meg lehet állítani	bemutatás	alapvető	csapat	Játék megállítása	
1.11	A játékból ki lehet lépni	bemutatás	alapvető	csapat	Kilépés	
1.12	A pálya négyzetekre van osztva	bemutatás	alapvető	megrendelő		
1.13	Egy mezőn egy láda állhat	bemutatás	alapvető	megrendelő		
1.14	Egy mezőn egy játékos állhat	bemutatás	alapvető	csapat		
1.15	A ládák nem nyomhatók össze	bemutatás	alapvető	megrendelő		
1.16	A ládák eltolása után csak szomszédos mezőre kerülhet	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.17	A ládát átlósan mozgatni nem lehet	bemutatás	alapvető	csapat	Láda mozgatása	
1.18	Egyszerre lehet több ládát mozgatni	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.19	A ládát csak tolni lehet	bemutatás	alapvető	csapat	Láda mozgatása	
1.20	A raktárnak falai és oszlopai vannak amin a ládák és a játékosok nem mehetnek át	bemutatás	alapvető	megrendelő	Láda mozgatása, 
Munkás mozgatása	
1.21	A ládák egymást el tudják tolni	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.22	Egy játékos több ládát is el tud tolni	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.23	Ha egy játékosra ládát tolunk, akkor a játékos a szomszédos négyzetre tolódik	bemutatás	alapvető	megrendelő		
1.24	Ha a munkás nem tud eltolódni mert fal, oszlop vagy másik láda van mögötte, a munkás meghal. 	bemutatás	alapvető	megrendelő		
1.25	A padlón egyes helyeken lyukak találhatók	bemutatás	alapvető	megrendelő		
1.26	Lyukakra ládát tolva a láda leesik 	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.27	Ha lyukra a játékos lép rá, vagy rajta van, meghal.	bemutatás	alapvető	megrendelő	Munkás mozgatása	
1.28	Némelyik lyuk csak akkor viselkedik lyukként, ha egy kapcsolón láda áll, egyébként padlónak tűnik	bemutatás	alapvető	megrendelő	Láda mozgatása	
1.29	A kapcsolón ládának kell állnia, hogy kinyissa a lyukat.	bemutatás	alapvető	megrendelő		
1.30	Ha munkás áll a kapcsolóra, akkor nem kapcsol.	bemutatás	alapvető	megrendelő		
1.31	A pályákon nincsen kijárat.	bemutatás	alapvető	csapat		
1.32	A játék véget ér, ha az összes láda a helyén van.	bemutatás	alapvető	megrendelő		
1.33	A játék véget ér, ha már nem lehet többet tolni.	bemutatás	alapvető	megrendelő		
1.34	Ha a játék véget ér, akkor a játékosnak lehetősége van újrakezdeni a pályát.	bemutatás	opcionális	csapat		
1.35	Az nyer, aki ekkorra a legtöbb ládát a helyére tolta.	bemutatás	alapvető	megrendelő		
 
2.3.2  Erőforrásokkal kapcsolatos követelmények
Azonosító	Leírás	Ellenőrzés	Prioritás	Forrás	Komment
2.1	Eclipse	nincs	opcionális	csapat	Java IDE
2.2	IntelliJ IDEA	nincs	opcionális	csapat	Java IDE
2.3	HSZK-s pc	bemutatás	alapvető	megrendelő	
2.4	Monitor	nincs	alapvető	megrendelő	
2.5	Egér	nincs	alapvető	megrendelő	
2.6	Billentyűzet	nincs	alapvető	megrendelő	
2.7	JRE8	bemutatás	alapvető	megrendelő	
2.8	Operációs rendszer Java támogatással	bemutatás	alapvető	megrendelő	
2.9	(White)StarUml	nincs	opcionális	csapat	UML modellező
2.10	Basecamp	nincs	alapvető	csapat	Projekt menedzsment
2.11 	Git	nincs	alapvető	csapat 	Elosztott verziókezelő
2.12	Github Account 	nincs	alapvető	csapat 	Git Tárhely

2.3.3  Átadással kapcsolatos követelmények
Azonosító	Leírás	Ellenőrzés	Prioritás	Forrás	Komment
 3.1	Szkeleton átadás 	bemutatás	alapvető 	megrendelő	márc. 21.
3.2	Proto átadás	bemutatás	alapvető 	megrendelő	ápr. 25.
3.3	Grafikus bemutató 	bemutatás	alapvető 	megrendelő	máj. 16.
3.4	Útmutató alapján telepíthető, külső segítség nélkül	bemutatás	fontos	megrendelő	
3.5	A programnak működnie kell a BME HSZK számítógépein	bemutatás	alapvető 	megrendelő	
 
2.3.4  Egyéb nem funkcionális követelmények
Azonosító	Leírás	Ellenőrzés	Prioritás	Forrás	Komment
 4.1	Tetszőleges háttértárról telepíthető 	bemutatás 	 opcionális	 csapat	 
4.2	Felhasználónak nincs szüksége semmilyen előismeretre	bemutatás	opcionális	csapat	
 
2.4	Lényeges use-case-ek
2.4.1  Use-case leírások 
Use-case neve	 Új játék indítása
Rövid leírás	 Új játék indul
Aktorok	 Játékos
Forgatókönyv	1. A játékos kiválasztja az Új játék indítása menüpontot
2. A játékos kiválasztja a pályát.
3. Elindul a játék, a kiválasztott pályával.

Use-case neve	 Pálya kiválasztása
Rövid leírás	 Az aktuális pálya kiválasztása, amin a játékosok játszani fognak
Aktorok	 Játékos
Forgatókönyv	 Egy listából kell kiválasztani a pályát.

Use-case neve	 Újraindítás
Rövid leírás	 A jelenlegi pálya újbóli elkezdése
Aktorok	 Játékos
Forgatókönyv	 A megfelelő menüpont kiválasztását követően a játék újraindul az aktuális pályával.

Use-case neve	 Kilépés
Rövid leírás	 Kilép az alkalmazásból
Aktorok	 Játékos
Forgatókönyv	 A megfelelő menüpont kiválasztását követően kilépünk a főmenübe.

Use-case neve	 Munkás mozgatása
Rövid leírás	 A játékos mozgatja a karakterét.
Aktorok	 Játékos
Forgatókönyv	   1. A játék kezdésétől kezdődően a megfelelő gombokkal irányíthatja a karakterét a játékos.
   2. A karakter egy ládához ér.

Use-case neve	 Láda mozgatása
Rövid leírás	 A játékos a karakterével tolja a karakter elött álló ládá(ka)t.
Aktorok	 Játékos
Forgatókönyv	1.	A láda előtt üres mező van, a láda erre a mezőre kerül, a munkás pedig a láda helyére.
2.	A láda előtt lyuk van, a láda eltűnik, a munkás a láda helyére kerül.
3.	A láda előtt fal vagy oszlop van, nem mozdul el semmi.
4.	A láda előtt kapcsoló van, a láda a kapcsolóra kerül, a munkás a láda helyére. A kapcsoló deaktiválja a hozzá tartozó lyukat.
5.	A láda előtt egy másik munkás áll.
   5.A.1. Ha a munkás előtt fal, oszlop, láda vagy lyuk              
   van, a munkás meghal.
   5.B.1. Ha a munkás előtt üres mező van, a munkás is a következő mezőre tolódik.
6.	A láda előtt egy másik láda van, ez esetben a következő ládára fut le a forgatókönyv. Ha a ládát lehet tolni, az előtte lévő ládák is mozdulnak vele együtt.

Use-case neve	 Játék megállítása
Rövid leírás	 Játékmenet leállítása.
Aktorok	 Játékos
Forgatókönyv	1.	Egy gomb lenyomására megáll a játék és mejelenik egy menü.
   1.A.1. A Játék folytatása menüpont kiválasztása.
   1.B.2. A játék újraindítása menüpont kiválasztása.
   1.C.3. A kilépés menüpont kiválasztása.

Use-case neve	 Játék folytatása
Rövid leírás	 Megállított játék folytatása.
Aktorok	 Játékos
Forgatókönyv	1.	A megfelelő menüpont kiválasztásával folytatjuk a játékot.

Use-case neve	 Pontok számítása
Rövid leírás	 A játékosok pontjainak számítása.
Aktorok	 Controller
Forgatókönyv	1.	A láda egy célra kerül.
   1.A.1. Ha a láda először került erre a célra, feljegyzésre kerül, és a játékos pontot kap érte.
   1.B.1.Ha a láda már járt ezen acélon, a játékos nem kap pontot.

Use-case neve	Pálya betöltése
Rövid leírás	A pálya elkezdésekor inicializálja a pályát.
Aktorok	Controller
Forgatókönyv	1.	A controller létrehozza a pályát, elhelyezi rajta a munkásokat és az egyéb elemeket.

Use-case neve	Játékállapot ellenőrzése
Rövid leírás	Ellenőrzi, hogy vége van-e a játéknak.
Aktorok	Controller
Forgatókönyv	1.	Minden ládamozgatás után ellenőrzi a célokat.
1.A.1. Ha minden célon van láda, a játék véget ért.
1.B.1. Ha van olyan cél, amin nincs láda, a játék folytatódik.

2.4.2  Use-case diagram
 
 
2.5	Szótár
akadály A pályán található építőelem, ezen nem tolható át láda, nem léphet rá játékos.
cél Egy speciális mező, melyre ládát tolva a játékos pontot kaphat.
építőelem A pályán található tárgy, ami a játékban speciális célt szolgál Pl. fal
fal A pályán található építő elem, amin a játékos nem tud átmenni, nem tud ládát keresztül tolni rajta.
játék elvesztése A játék egy lehetséges végződése, akkor következik be, ha a másik játékos több pontot gyűjtött össze, vagy nem tudunk már több ládát mozgatni és nem a célon vannak.
játék megnyerése A játék egy lehetséges végződése, akkor következik be, ha a játékos gyűjti össze a legtöbb pontot.
játékos A játék során a felhasználó a játékost irányítja.
kapcsoló A játék során felhasznált építőelem, ami a lyukakat irányítja.
láda A játék során felhasznált építőelem, amit a játékos tud tolni, hogy a célra tolja.
lyuk A játék során a padló helyett lévő építőelem. Ha ládát tolunk rá leesik, ha játékos áll rajta meghal.
mező A pálya egy építőeleme.
üres mező Olyan mező, ami cél, vagy nincs rajta semmilyen meghatározott elem.
meghal Amikor egy másik játékos megöli a játékost, annak aki meghal, véget ér a játék.
padló A pályán található építőelem, amin a játékos és a láda mozoghat.
pálya A játéktér, amin a játék zajlik, ezen vannak a pályát felépítő elemek és a játékos
pont A játék során összegyűjthető jutalom, akkor kapjuk ha a játék céljáért teszünk, pl. egy pályát megnyerünk.
2.6	Projekt terv
2.6.1. Csapat
Az 5 fős csapaton belül a feladatokat úgy próbáljuk meg elosztani, hogy egyenletes terhelés jusson minden csapattagra, eközben próbáljuk tartani azt, hogy ki melyik feladatot szeretné csinálni.
Név	Felelősség
Toplak Balázs	Kód, Dokumentáció
Szalontai Jenő	Menedzsment, Dokumentáció
Lőrincz Balázs	Kód,UML
Lontai Bendegúz (Csapatvezető)	UML, Dokumentáció
Palkovics Gábor	Kód, Dokumentáció

2.6.2. Kommunikáció
Verziókezelés
Mivel többen dolgozunk a projekten, ezért fontos, hogy mindíg, mindenki számára elérhető legyen a forráskód, és a dokumentáció, és az UML-ek is elérhetőek kell, hogy legyenek, ezért választottuk a Git verziókezelő szoftvert, ezen kívül a Basecamp menedzser rendszert is használjuk, ide kerülnek fel majd a fontosabb feladatok, itt lesznek ezek kiosztva, és ide kerülnek majd fel a dokumentációk, ezen kívül ez a platform egy kommunikációs csatornát is biztosít majd számunkra.
Facebook
A csapatnak létrehoztunk egy facebook chatet is, ahol gyorsan tudunk információt cserélni.
Megbeszélések
Hetente (vagy akár sűrűbben is) összeülünk, és kiosztjuk a feladatokat, és megbeszéljük, hogy hogy állunk az adott taszkokkal, és a problémákat, kérdéseket is megbeszéljük, a nagyobb problémákat megpróbáljuk megoldani együtt. Ezen kívül szerdánként a laborokon is találkozunk, és megbeszéljük a feladatokat.
2.6.3. Használt programok
Verziókezelés 
A szoftver verziókezeléséhez a fentebb említett Git-et használjuk.
Dokumentáció
A dokumentációban található UML diagramokhoz WhiteStarUML-t és StarUML-t használunk.
Ezen kívül a JavaDoc-ot használjuk a programkód dokumentálásához, és ezen kívül a Microsoft Office Word-öt használjuk a további dokumentáláshoz.
Fejlesztőkörnyezet
A forráskódot Eclipse, és IntelliJ IDEA fejlesztőkörnyezetek segítségével írjuk.
2.6.4. Mérföldkövek, határidők
Dátum	Leírás	Ellenőrzés
2018.febr.19.	Követelmény, projekt, funkcionalitás	beadás
2018.febr.26.	Analízis modell kidolgozása 1.	beadás
2018.márc.5.	Analízis modell kidolgozása 2.	beadás
2018.márc.12.	Szkeleton tervezése	beadás
2018.márc.19.	Szkeleton 	bemutatás
2018.márc.26.	Prototípus koncepciója	beadás
2018.ápr.9.	Részletes tervek	beadás
2018.ápr. 16.	Prototípus	tesztelés
2018.ápr.23.	Prototípus	bemutatás
2018.máj.2.	Grafikus változat specifikálása	beadás
2018.máj.7.	Grafikus változat készítése	tesztelés
2018.máj.14.	Grafikus változat	bemutatás
2018.máj.18.	Összefoglalás	beadás

A feladatot három nagy részre bontjuk, a nagyobb részeket félkövér betűtípussal jelöljük.
A Szkeleton egy program, amelyben már valamennyi, a végső rendszerben is szereplő objektum megtalálható. Az objektumoknak nincsenek megvalósítva a metódusaik, ezek csak a saját nevüket írják ki a képernyőre, ha meghívódnak, majd meghívja azokat a metódusokat, amelyeket meg kell hívnia annak érdekében, hogy a megfelelő hatást váltsa ki a rendszerben. Amennyiben a metódus valamilyen feltétel fennállása esetén hív meg másik metódusokat, akkor interaktívan a képernyőre ki kell írnia feltételt, és az arra kapott válasz alapján kell tovább haladni a továbbiakban. A szkeleton alkalmas kell legyen arra, hogy a forgatókönyvek, és a szekvencia diagramok ellenőrizhetőek legyenek. A képernyő itt csak a karakteres “konzol”-t jelenti, így biztosítható a program egyszerűsége.
 
A prototípus célja hogy bemutassa a program fontosabb feladatainak a működését. A végleges program olyan verziója, melyből még hiányzik a grafikus interfész, de tervezési szempontból elkészültnek számít. A program futásához, és helyes működéséhez szükséges algoritmusok véglegesnek tekinthetőek. Grafikus felület hiányában a kimenetet konzolos ablakon jelenítjük meg, és fájlba írjuk.
A grafikus (teljes) változatban a prototípust látjuk el grafikai elemekkel. Itt már a játék a megszokott élményt nyújtja a felhasználó számára, elérhetővé válik az egérrel kattintható menü, a különböző funkciójú gombok grafikus reprezentációja. A pályák grafikai elemei itt kerülnek implementálásra.
2.7	Napló
Kezdet	Időtartam	Résztvevők	Leírás
2018.02.18. 16:00	2 óra	Szalontai
Toplak
Lőrincz
Palkovics
Lontai	Értekezlet
Döntés: Szalontai megírja a dokumentáció Bevezetését. Toplak megírja a dokumentáció Áttekintését. Lőrincz megírja a Követelményeket Áttekintését. Palkovics megírja a lényeges use-case-eket. 
Lontai megírja a Projekt tervet

2018.02.18. 18:00	2 óra	Szalontai	Tevékenység: Szalontai megírja a dokumentáció Bevezetését.
2018.02.18. 18:00	2 óra	Toplak	Tevékenység: Toplak megírja a dokumentáció Áttekintését
2018.02.18. 18:00	2 óra	Lőrincz
	Tevékenység: Lőrincz megírja a Követelményeket Áttekintését
2018.02.18. 18:00	2 óra	Palkovics	Tevékenység: Palkovics megírja a lényeges use-case-eket, 
2018.02.18. 18:00	2 óra	Lontai	Lontai megírja a Projekt tervet
2018.02.18. 20:00	2 óra 	Szalontai
Toplak
Lőrincz
Palkovics
Lontai	Értekezlet
Szalontai Toplak Lőrincz Palkovics Lontai négyszem elv szerint áttekintik a kész dokumentációt
Döntés
Szükséges pontosítások elvégzése


