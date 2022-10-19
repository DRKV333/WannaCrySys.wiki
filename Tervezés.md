# Bevezetés

A projekt célja egy online áruház rendszer megvalósítása, mely CAFF formátumú animált képfájlok megosztását teszi lehetővé. A felhasználók regisztráció, illetve bejelentkezés után CAFF fájlokat töltenek fel, egy, a képhez rendelt cím megadása mellett. A felhasználók kereshetnek cím alapján az összes, a rendszerbe feltöltött CAFF fájl között. Ezeket a fájlokat a felhasználók megvásárolhatják, letölthetik, valamint megjegyzéseket fűzhetnek hozzájuk. Egy felhasználó csak akkor tölthet le egy adott CAFF fájlt, ha előzőleg azt már megvásárolta. Egy CAFF fájl címét csak annak feltöltője módosíthatja, aki a CAFF fájlt ki is törölheti. A megjegyzéseket módosíthatja, vagy kitörölheti azok írója. A rendszer minden felhasználóról tárol bizonyos adatokat (pl: felhasználó név), melyeket a regisztráció során meg kell adni. A felhasználók saját adataikat regisztráció után is módosíthatják. Ezek az adatok felhasználhatók a CAFF fájlok, illetve kommentek tulajdonosának megnevezésére a kliens felületen.

A rendszer rendelkezik még egy adminisztrátor felhasználóval is, aki bármilyen erőforráshoz (CAFF fájlok, megjegyzések) hozzáférhet, mintha azok feltöltője/tulajdonosa lenne.

Az online áruházat a felhasználók egy Flutter alapú mobil kliens segítségével érhetik el, mely REST API-n keresztül, egy ASP.NET Core-ban megvalósított szerverrel kommunikál. A rendszer részét képezi még egy natív, C++ nyelven írt komponens is, mely előnézeti képeket generál a feltöltött CAFF fájlokból, melyek a szerveren keresztül elérhetőek a kliens számára. A kliens megjeleníti az előnézeti képeket a felhasználó számára. A szerver a feltöltött adatokat egy MSSQL adatbázisban tárolja. Kivételt képeznek ez alól a CAFF fájlok, illetve azok előnézeti képei, melyek a fájlrendszerben kerülnek tárolásra, az adatbázis ezekről csak metaadatokat tartalmaz.

## A felhasználók által elérhető funkciók

* Regisztráció
* Felhasználói adatok módosítása
* Felhasználói profil törlése
* Bejelentkezés
* CAFF fájl feltöltése (a cím megadása mellett)
* CAFF fájl törlése
* CAFF fájl címének módosítása
* Keresés az összes CAFF fájl között cím alapján
* CAFF fájl megvásárlása
* CAFF fájl letöltése
* CAFF fájlhoz megjegyzés fűzése
* Megjegyzés törlése
* Megjegyzés módosítása

A rendszerben két aktor található: a **felhasználó** és az **adminisztrátor**. A felhasználó tud regisztrálni vagy a meglévő fiókjába belépni. Az autentikációt követően lehetősége van a saját profilját módosítani és törölni, CAFF fájlt keresni, fel-, illetve letölteni, saját CAFF fájlt törölni, annak címét módosítani, CAFF fájlokhoz megjegyzést írni, korábban írt megjegyzést módosítani, törölni.

_A felhasználó lehetséges interakcióit bemutató usecase diagram:_

[![usecase_user](https://user-images.githubusercontent.com/30904009/193577875-82519a84-131f-43a3-b50a-f31accfe20cf.png)](https://user-images.githubusercontent.com/30904009/193577875-82519a84-131f-43a3-b50a-f31accfe20cf.png)

Az adminisztrátor rendelkezik a felhasználó összes jogosultságával, kivéve a regisztrációt. Ezeken felül képes más felhasználók profilját, megjegyzését, illetve feltöltött CAFF fájlját módosítani, illetve törölni.

_Az adminisztrátor lehetséges interakcióit bemutató usecase diagram:_ 

[![usecase_admin](https://user-images.githubusercontent.com/61555703/193323831-4a3d99cf-5fca-433c-8604-da3967ea0109.png)](https://user-images.githubusercontent.com/61555703/193323831-4a3d99cf-5fca-433c-8604-da3967ea0109.png)

## Biztonsági követelmények és célok

A funkciók és a követelmények megadása után szükség van még a rendszer és a rendszert körbevevő környezet meghatározására. A funkciók alapján jól látható, hogy a rendszerben több komponens kommunikál egymással valamint a rendszert a rendszer határain kívülről még felhasználók is elérhetik. Mivel a rendszer határain kívülről a felhasználók elérhetik a belső rendszert ezért ez egy esetleges biztonsági kockázat lehet amivel foglalkozni kell a védelem szempontjából.

A belső rendszer számos funkciót valósít meg melyekhez különböző komponenseket használ a működés során, ilyen például az adatbázis vagy a CAFF parser komponens. A működés során biztosítani kell, hogy a külső felhasználók ne férjenek hozzá minden komponenshez mivel ez biztonsági kockázatot jelenthet a rendszer számára.

Mivel a backend szolgáltatást a felhasználók a rendszeren kívülről érkező kérések formájában érik el ezért biztosítani kell, hogy ez a kapcsolat kellően biztonságos legyen (HTTPS protokoll), és ne legyen hozzáférhető harmadik fél számára.

<i>A rendszer határai és a külső felhasználók:</i>

[![systemplan](https://user-images.githubusercontent.com/30904009/194890017-b29a2a5a-0a0e-431d-a360-627ec98d1455.png)](https://user-images.githubusercontent.com/30904009/194890017-b29a2a5a-0a0e-431d-a360-627ec98d1455.png)

A biztonsági követelményeket a CIA + AAA szabvány szerint kerültek specifikálásra, amelyet az alábbi pontok részleteznek:

<strong>Bizalmasság (Confidentiality):</strong>
 * A rendszerben tárolt felhasználói adatokat úgy kell tárolni, hogy ahhoz csak a felhasználó és adott esetben a rendszer adminisztrátora férhessen hozzá.
 * A felhasználók jelszavait olyan formában tárolja a rendszer, hogy azt senki ne ismerhesse fel, beleértve a felhasználót és az adminisztrátort is.
 * A jelszó az adatbázisban hashelt formában tárolódik.

<strong>Integritás (Integrity):</strong>
 * A felhasználók csak a saját adataikat módosíthatják a rendszerben.
 * A felhasználók csak az általuk feltöltött CAFF fájlt törölhetik és csak annak módosíthatják a címét.
 * A felhasználók csak az általuk írt kommenteket módosíthatják, illetve törölhetik.
 * Az adminisztrátorok módosíthatják más felhasználók adatait.
 * Az adminisztrátorok módosíthatják a más felhasználók által feltöltött CAFF fájlok címét, illetve törölhetik a fájlt.
 * Csak az adminisztrátori szerepkörrel rendelkező felhasználók módosíthatják, vagy törölhetik más felhasználók kommentjeit.
 
<strong>Elérhetőség (Availability):</strong>
 * A szolgáltatás tetszőleges időben elérhető.
 * A felhasználók a szolgáltatás minden funkcióját bármikor használhatják.

<strong>Autentikáció (Authentication):</strong>
 * A rendszer használatához a felhasználóknak azonosítaniuk kell magukat.
 * A rendszerben lévő bármely funkció csak autentikált felhasználók számára elérhető.

<strong>Hozzáférésvédelem (Authorization):</strong>
 * A felhasználók csak a saját adataikhoz férnek hozzá.
 * A felhasználók csak azokat a CAFF fájlokat tölthetik le, melyekhez vásárlás útján hozzáférést szereztek.
 * Csak az adminisztrátori szerepkörrel rendelkező felhasználók férhetnek hozzá más felhasználók adataihoz.

<strong>Naplózás (Accounting):</strong>
 * A rendszernek a felhasználók és az adminisztrátorok minden lépését naplóznia kell a rendszernek, hogy az esetleges visszaélések esetén visszakereshető legyen, hogy melyik felhasználó mit csinált a rendszerben.

# Threat assessment

## **Assetek meghatározása**

A threat assessment első lépéseként azonosítjuk az elkészülendő rendszerben szereplő asseteket a korábbiakban definiált use-case-ek iteratív elemzésével, a szintén korábbiakban definiált biztonsági követelményeket is szem előtt tartva.

**Emberi assetek**

Emberi assetnek számítanak a rendszerrel interakcióiba lépő felhasználók, illetve a kitüntetett szerepkörrel rendelkező adminisztrátor felhasználó is. Továbbá a rendszert üzemeltető dolgozókat, valamint a fizikai assetek tulajdonosait is idesorolhatjuk.

**Fizikai assetek**

A fizikai assetek közé soroljuk az elkészült alkalmazást futtatásához szükséges fizikai szervereket, az alkalmazás működéséhez szükséges adatokat tároló adatbázist és fizikai tárhelyeket. Ezeken kívül az alkalmazás eléréséhez szükséges hálózati eszközök is ide sorolhatóak.

**Logikai assetek**

A rendszert alkotó belső (nem fizikai) komponenseket logikai assetként kezeljük, általánosan ezek azok a szoftverkomponensek, melyek a korábban ismertetett funkciókat megvalósítják. Ilyen komponens például a kliensalkalmazásból (mobil alkalmazás) érkező felhasználói kéréseket kezelő webszerver. Mivel minden tevékenység bejelentkezéshez kötött, szükség van egy autentikációt megvalósító komponensre. Ennek a komponensnek szüksége van a felhasználók adataira, ezeket egy adatbázisban fogunk tárolni, amelynek kezeléséért a felhasználói adatkezelő komponens felel. A képeket feltöltéskor, illetve letöltéskor a CAFF data controller komponens kezeli. Ez tartja a kapcsolatot a már eddig feltöltött képek adatbázisával, illetve a CAFF formátumú fájlokat feldolgozó komponenssel. Utóbbinak elküldi a nyers, felhasználó által feltöltött képet és az pedig visszaadja a feldolgozott CAFF fájlt. Mindezek mellett biztosítani kell, hogy valóban csak a bejelentkezett felhasználók tölthessenek fel, módosíthassanak, töröljenek képeket, valamint csak az adminisztrátorok kezelhessék más felhasználók adatait, képeit, így szükség van egy authorizációs komponensre is. Ez a komponens dönti el, hogy a kérést végrehajtani kívánó felhasználó rendelkezik-e a megfelelő jogosultsági szinttel, azaz végrehajtásra kerülhet-e az adott művelet, vagy sem. 

<i>Ezek alapján a rendszer adatfolyam ábrája:</i>

[<img src="https://user-images.githubusercontent.com/61555703/194647818-1c00efc4-eceb-4384-9503-bbedac5a69ab.png" alt="data_flow" width="800" />](https://user-images.githubusercontent.com/61555703/194647818-1c00efc4-eceb-4384-9503-bbedac5a69ab.png)

## **Támadó modellek meghatározása**

 A threat assessment második lépéseként azonosítjuk az elkészülendő rendszer komponenseinek, a rendszert alkotó assetek potenciális gyengeségeit és a lehetséges veszélyforrásokat. Utóbbi rendszerezéséhez a Microsoft STRIDE keretrendszert használjuk, melynek elemeit vesszük sorra az alábbiakban. Egyes elemekhez példaként támadási szcenáriókat (abuse case-ek) is felsorolunk.

**Spoofing (Megszemélyesítés)**

Az ezzel kapcsolatos veszély elsősorban az, hogy egy külső szereplő, más néven támadó, egy hiteles felhasználónak adja ki magát, az ő fiókját használva műveleteket végez a rendszerben. Ilyen támadási szcenáriók (abuse case) lehetnek például:

* CAFF fájlok letöltése
* CAFF Fájlok törlése
* Felhasználók adatainak megváltoztatása
* Más nevében hozzászólások írása
* Hozzászólások eltávolítása
* Felhasználói fiókok törlése

Ide sorolható az az eset is, hogy egy adott támadó nem egy adott felhasználót személyesít meg, hanem egy adott komponensét a rendszernek, a tervezéskor erre is gondolni kell.

**Tampering (Hamisítás)**

Hamisításról akkor beszélünk, ha egy adott támadó a komponensek közti kommunikációt támadja, az adatbázisban valótlan adatot juttat, meglévő adatot illegálisan módosít. 

**Repudiation (Tevékenységek letagadása)**

A rendszerünket úgy kell kialakítani, hogy az egyes elvégzett műveletekről egyértelműen be tudjuk azonosítani, hogy ki hajtotta végre azokat. Ennek kiemelt jelentősége van az adminisztrátor szerepkörrel rendelkező felhasználók esetén, mivel a rendszerben tárolt adatokat szabadon módosíthatják és törölhetik, így több kárt tudnak okozni, mint egy belépett felhasználó.

**Information disclosure (Információ szivárgás)**

Információszivárgásról akkor beszélünk, ha egy támadó hozzájutott valamilyen a rendszerben tárolt adathoz. Ennek elkerülése miatt biztosítani kell, hogy mindig csak a szükséges adatokat továbbítjuk az egyes komponensek között, azok kommunikációs csatornáját elérhetetlenné tesszük mindenki, beleértve a felhasználók számára is.

**Denial of service (Szolgáltatás-megtagadás)**

Szolgáltatásmegtagadás alapú támadások során a támadó a rendszert, vagy annak valamely komponensét olyan szinten terheli, hogy azt a tényleges felhasználók nem érik el. Ilyen támadási szcenáriók (abuse case) lehetnek például:

* Nagyon sok kérés egyidejű küldésével terheli a rendszert és annak erőforrásait (DDos attack), ezt folytatja amíg a szolgáltatás teljesen elérhetetlenné nem válik.
* Nagy mennyiségű helytelen adattal feltölti a támadó a rendelkezésre álló tárhelyet, így azt a rendszer nem tudja a továbbiakban használni.

**Elevation of privilege (Jogosultsági szint emelése)**

Ezen fajta támadás lényege az, hogy a támadó valahogy eléri, hogy az általa használt felhasználó magasabb szerepkörbe kerüljön, ezzel a nagyobb jogosultsági körrel, pedig más támadásokra is megteremti a lehetőséget. Jelen alkalmazásban ez azt jelenti, hogy a felhasználó eléri, hogy adminisztrátor szerepkörbe kerüljön, majd ezt kihasználva láthatja és módosíthatja a rendszerben szereplő összes adatot.
    
## **Szükséges biztonsági funkcionalitások**

A korábbiakban ismertetett támadó modellek és abuse case-ek alapján szükséges meghatároznunk, hogy az elkészülendő rendszerben milyen biztonsági funkcionalitást szükséges majd megvalósítanunk ahhoz, hogy az alkalmazás minél jobban védve legyen az egyes támadásokkal szemben. 
    
Ezen funkcionalitások közül a legelső és talán az egyik legfontosabb az autentikáció kérdése, amit számos módszerrel kivitelezhetünk. Tekintve, hogy a rendszerrel a felhasználók egy mobilalkalmazáson keresztül lépnek kapcsolatba, érdemes lehet az autentikációt jelszóval vagy valamilyen telefonra telepíthető autentikációs szolgáltatást megvalósító alkalmazás segítségével megoldani (pl.: Microsoft Authenticator). Az elkészülendő rendszerünkben az előbbi, jelszavas megoldást fogjuk választani. Az információ szivárgások elkerülése érdekében a jelszavakat hash-elve tároljuk az adatbázisban (hashelés és sózás), továbbá a jelszavakkal kapcsolatban is szabunk meg bizonyos kritériumokat (pl.: jelszó minimális hossza, szükséges karakter típusok). 

Mivel a rendszerben kétféle szerepkör is létezik, ezért szükséges egy szerep alapú autorizációs mechanizmust is implementálnunk. Ezt tokenek segítségével fogjuk megvalósítani, vagyis csak akkor végezhető el egy művelet szerveroldalon, ha a kérés tartalmaz egy érvényes tokent. Ezen token alapján fogjuk meghatározni, hogy a bejelentkezett felhasználónak van-e jogosultsága végrehajtani a kért műveletet.

Ahhoz, hogy megfelelően védekezzünk a letagadások ellen, szükséges minden elvégzett műveletet loggolnunk, ennek legfőképp az adminisztrátorok esetén van szerepe, hiszen ők módosíthatnak a legtöbb dolgot a rendszerben.

Ezeken kívül biztosítanunk kell azt is, hogy egy autentikált felhasználó, aki jogosultan végez el egy adott műveletet, azzal ne okozhasson kárt a rendszer működésében. Ide tartozik például az, hogy a feltöltendő CAFF fájlok méretét felülről korlátozzuk, nem engedünk bármekkora fájlokat feltölteni, mivel ha egy felhasználó túl nagy fájlt próbál feltölteni, azzal akadályozhatja a szolgáltatás működését, de akár el is fogyaszthatja a rendelkezésre álló memóriát is.

# Architektúra tervek

## A rendszer architektúrája

[![image](https://user-images.githubusercontent.com/47665690/194767335-aba27a22-ff3e-4801-ba54-89a982259868.png)](https://user-images.githubusercontent.com/47665690/194767335-aba27a22-ff3e-4801-ba54-89a982259868.png)

## A rendszer struktúrája

A rendszer összesen 13 interfészt nyújt a felhasználóknak

**Register:** A felhasználó ezen az interfészen keresztül regisztrálhat.\
**Login:** Ezen az interfészen keresztül tudnak belépni a felhasználók a rendszerbe.\
**Create comment:** A felhasználók írhatnak kommenteket a rendszerben.\
**Modify own comment:** Ezen az interfészen keresztül a felhasználók módosíthatják saját kommentjeiket.\
**Delete own comment:** Ezen az interfészen keresztül a felhasználók törölhetik saját kommentjeiket.\
**Modify own profile:** Ezen az interfészen keresztül a felhasználók módosíthatják saját személyes adataikat.\
**Delete own profile:** Ezen az interfészen keresztül a felhasználók törölhetik a saját profiljukat.\
**Upload CAFF file:** Ezen az interfészen keresztül a felhasználó feltölthet egy CAFF fájlt.\
**Modify own CAFF file:** Ezen az interfészen keresztül a felhasználók módosíthatják saját feltöltött CAFF fájljaikat.\
**Search CAFF file:** Ezen az interfészen keresztül a felhasználók kereshetnek az összes feltöltött CAFF fájlból.\
**Buy CAFF file:** Ezen az interfészen keresztül a felhasználók megvásárolhatják bármelyik feltöltött CAFF fájlt.\
**Download CAFF file:** Ezen az interfészen keresztül a felhasználók megvásárolhatják a már megvásárolt CAFF fájljaikat.\
**Delete own CAFF file:** Ezen az interfészen keresztül a felhasználók törölhetik a saját CAFF fájljaikat.

A felhasználó hitelesítése és azonosítása a Authentication and Authorization komponens végzi. A felhasználók regisztrálását, belépését, beállítások, illetve a kommentekhez tartozó műveleteket a User manager komponens kezeli. Az adatokat pedig a User Database komponens tárolja. A CAFF fájlok feltöltését, letöltését, a CAFF fájlok közötti keresést a CAFF manager komponens kezeli. A fájlok tárolása a CAFF adatbázisban történik. A CAFF fájlok feldolgozását a CAFF parser komponens végzi.

## A rendszer viselkedése

A rendszer fontosabb folyamataihoz tartozó működést szekvencia diagramok segítségével jelenítettük meg a tervben. Ilyen folyamatok a felhasználó regisztrációja, bejelentkezése, CAFF fájl feltöltése, CAFF fájl címének a módosítása és a CAFF fájl törlése. Az egyes interakciók a visszakereshetőség miatt loggolásra kerülnek a rendszerben.

### Felhasználó regisztrációja

A felhasználó a regisztrációhoz szükséges adatok (felhasználónév, jelszó) megadásával kezdi meg a regisztrációs folyamatot. A regisztrációs adatokat a UserManagement komponens kapja meg, majd eldönti, hogy létezik-e felhasználó az adott névvel. Ha nem létezik akkor ellenőrzi, hogy a jelszó megfelel-e a password policy szabályainak. Ha igen, sikeres a regisztráció, ha nem akkor sikertelen. Abban az esetben, ha a felhasználó által megadott név már létezik a rendszerben, akkor a regisztráció sikertelen.

[![registration](https://user-images.githubusercontent.com/61682207/194725397-68ef78b6-d2df-46e6-82a2-6cb26e2eef7e.PNG)](https://user-images.githubusercontent.com/61682207/194725397-68ef78b6-d2df-46e6-82a2-6cb26e2eef7e.PNG)

### Felhasználó bejelentkezése

A felhasználó megadja a bejelentkezéshez szükséges adatokat. Az adatok a UserManagement komponenshez kerülnek, ahol a rendszer feldolgozza az adatokat és eldönti, hogy a felhasználó regisztrálva van-e. Ha a megadott adatok hozzárendelhetők egy felhasználóhoz a rendszerben, akkor a felhasználó bejelentkeztetése megtörténik. Ha a felhasználó nem létezik a rendszerben, vagy rossz felhasználónév, jelszó párost ad meg, akkor a bejelentkezés sikertelen.

[![login](https://user-images.githubusercontent.com/61682207/194725564-a86a6952-1a92-47a9-88dc-0d0e7c1dfba1.PNG)](https://user-images.githubusercontent.com/61682207/194725564-a86a6952-1a92-47a9-88dc-0d0e7c1dfba1.PNG)

### CAFF fájl feltöltése

A CAFF fájl feltöltését, a CAFFManager komponens kezeli. A komponens először ellenőrzi, hogy a felhasználó azonosítva van-e, ha igen akkor elvégzi a fájl parszolását, majd megkezdi a fájl feltöltését a rendszerbe. Ha a felhasználó nincs azonosítva akkor a feltöltés sikertelen.

[![caff_upload](https://user-images.githubusercontent.com/61682207/194725595-b97f5398-076e-4d8d-b832-e21565b9c88b.PNG)](https://user-images.githubusercontent.com/61682207/194725595-b97f5398-076e-4d8d-b832-e21565b9c88b.PNG)

### CAFF fájl címének a módosítása

A CAFF fájl címének a módosítását a CAFFManager komponens végzi. Ilyenkor a felhasználó kiválasztja, hogy melyik fájlt szeretné módosítani és megadja az új címet. A CAFFManager a UserManager komponenshez fordul és ellenőrzi, hogy a felhasználónak van-e joga módosítani a fájlt. Ha igen, a fájl módosítása megtörténik, ha nem a módosítás sikertelen.

[![modify_title](https://user-images.githubusercontent.com/61682207/194725651-8b471c4a-0925-4352-a6e0-72bb978b813f.PNG)](https://user-images.githubusercontent.com/61682207/194725651-8b471c4a-0925-4352-a6e0-72bb978b813f.PNG)

### CAFF fájl törlése

A CAFF fájl törlését a CAFFManager komponens végzi. A CAFFManager komponens először ellenőrzi, hogy a felhasználónak van-e joga a fájl törléséhez. Ha igen, akkor törli a fájlt, ha nem akkor a fájl törlésének folyamata sikertelen.

[![delete](https://user-images.githubusercontent.com/61682207/194725674-536d7a2e-8456-40e7-af47-cb503e1bb70e.PNG)](https://user-images.githubusercontent.com/61682207/194725674-536d7a2e-8456-40e7-af47-cb503e1bb70e.PNG)

### Komment módosítása

A komment módosítása folyamatnál a CAFFManager komponens először megvizsgáltatja a UserManager segítségével, hogy az adott felhasználónak, van-e joga ahhoz, hogy módosítsa a fájlt. Ha a felhasználó módosíthatja, akkor, a fájl megjegyzése módosul és visszamentésre kerül az adatbázisba. Ha a felhasználónak nincs joga módosítani a megjegyzést, akkor a folyamat hibás.

[![modify_comment](https://user-images.githubusercontent.com/61682207/194725801-aec3c82e-64f3-4c5c-a8c2-6c58ef4ccda2.PNG)](https://user-images.githubusercontent.com/61682207/194725801-aec3c82e-64f3-4c5c-a8c2-6c58ef4ccda2.PNG)

# Tesztelési terv

Annak érdekében, hogy biztosítsuk az elkészült szoftver megfelelését az eddig leírt funkcionális, valamint biztonsági követelményeknek, különböző tesztelési módszereket tervezünk alkalmazni. A projekt komponensei különböző keretrendszereket használnak, így ezekhez mind különböző tesztelési technológiák érhetők el.

Keretrendszertől függetlenül a projekt minden részére alkalmazható a manuális code review módszere. A megírt kódot informális ellenőrzésnek vetjük alá, melyet olyan személy végez, aki nem vett részt közvetlenül az adott kódrészlet létrehozásában.

## A natív modul tesztelése

A C++ nyelven írt kód ellenőrzésére automatikus statikus analízis eszközöket használunk. (pl: SonarLint, CppCheck) Ezek futtatása a fejlesztési folyamat részeként történik, közvetlenül a fejlesztőeszközbe integráltan. Gyakori memória kezelési hibák detektálásának céljából a fordító beépített address sanitizer funkcióját alkalmazzuk. Mélyrehatóbb elemzés fuzzer eszköz alkalmazásával történik. A modul fejlesztésekor a MISRA C++ 2008 coding standard ajánlásait fogjuk követni. (Ezek nagy részét a SonarLint képes ellenőrizni.)

## Az ASP.NET szerver tesztelése

A C# kódot automatikus statikus analízisnek vetjük alá, a fejlesztőeszközbe integrált eszközök segítségével. (pl: SonarLint) A funkcionális követelmények teljesülését unit tesztek készítésével ellenőrizzük. Fejleszteskor a Microsoft által is alkalmazott, a .NET dokumentációban leírt C# Coding Convention ajanlásait fogjuk követni. (Ezek betartásában segítenek a SonarLint szabályai, valamint a fordító beépített analizátorai.) 

## A Flutter mobil kliens tesztelése

A Dart kódon automatikus statikus analízist végzünk, a Dart SDK beépített linter funkcióinak felhasználásával. A funkcionális követelmények teljesülését manuális, informális end-to-end tesztelés által ellenőrizzük. A fejlesztés közben az Effective Dart ajanlásait fogjuk követni, melyeket az SDK linter szabályai ellenőriznek.