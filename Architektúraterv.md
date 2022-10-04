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

![usecase_user](https://user-images.githubusercontent.com/30904009/193577875-82519a84-131f-43a3-b50a-f31accfe20cf.png)

Az adminisztrátor rendelkezik a felhasználó összes jogosultságával, kivéve a regisztrációt. Ezeken felül képes más felhasználók profilját, megjegyzését, illetve feltöltött CAFF fájlját módosítani, illetve törölni.

_Az adminisztrátor lehetséges interakcióit bemutató usecase diagram:_ 

![usecase_admin](https://user-images.githubusercontent.com/61555703/193323831-4a3d99cf-5fca-433c-8604-da3967ea0109.png)

## Biztonsági követelmények és célok

A funkciók és a követelmények megadása után szükség van még a rendszer és a rendszert körbevevő környezet meghatározására. A funkciók alapján jól látható, hogy a rendszerben több komponens kommunikál egymással valamint a rendszert a rendszer határain kívülről még felhasználók is elérhetik. Mivel a rendszer határain kívülről a felhaszálók elérhetik a belső rendszert ezért ez egy esetleges biztonsági kockázat lehet amivel foglalkozni kell a védelem szempontjából.

A belső rendszer számos funkciót valósít meg melyekhez különböző komponenseket használ a működés során, ilyen például az adatbázis vagy a a CAFF parser komponens. A működés során biztosítani kell, hogy a külső felhasználók ne férjenek hozzá minden komponenshez mivel ez biztonsági kockázatot jelenthet a rendszer számára.

Mivel a backend szolgáltatás a felhasználók a rendszeren kívülről érkező kérések formájában érik el ezért biztosítani kell, hogy ez a kapcsolat kellően biztonságos legyen (HTTPS protokoll), és ne legyen hozzáférhető harmadik fél számára.

<i>A rendszer határai és a külső felhasználók:</i>

![system_borders](https://user-images.githubusercontent.com/61682207/192163751-00fff5a2-c6a7-4c4a-9aed-8c6a052ea82f.png)

A biztonsági követelményeket a CIA + AAA szabvány szerint kerültek specifikálásra, amelyet az alábbi pontok részleteznek:

<strong>Bizalmasság (Confidentiality):</strong>
 * A rendszerben tárolt felhasználói adatokat úgy kell tárolni, hogy ahhoz csak a felhasználó és adott esetben a rendszer adminisztrátora férhessen csak hozzá.
 * A felhasználók jelszavait olyan formában tárolja, a rendszer, hogy azt senki ne ismerhesse fel, beleértve a felhasználót és az adminisztrátort is.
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

 A threat assessment első lépéseként azonosítjuk az elkészülendő rendszerben szereplő asseteket a korábbiakban definiált use-case-ek iteratív elemzésével, a szintén korábbiakban definiált biztonsági követelményeket is szemelőtt tartva.

 ### **Emberi assetek**

Emberi assetnek számítanak a rendszerrrel interakcióiba lépő felhasználók, illetve a kitüntetett szerepkörrel rendelkező adminisztrátor felhasználó is. Továbbá a rendszert üzemeltető dolgozókat, valamint a fizikai assetek tulajdonosait is idesorolhatjuk.

### **Fizikai assetek**

A fizikai assetek közé soroljuk az elkészült alkalmazást futtatásához szükséges fizikai szervereket, az alkalmazás működéséhez szükséges adatokat tároló adatbázist és fizikai tárhelyeket. Ezeken kívül az alkalmazás eléréséhez szükséges hálózati eszközök is ide sorolhatóak.

### **Logikai assetek**

A rendszert alkotó belső (nem fizikai) komponenseket logikai assetként kezeljük, általánosan ezek azok a szoftverkomponensek, melyek a korábban ismertetett funkciókat megvalósítják. Ilyen komponens például a mobilalkalmazás, amin keresztül a felhasználók használhatják a rendszert, másképpen fogalmazva ez az a komponens, amin keresztül a külvilágból a rendszer elérhető. Hasonlóképp logikai assetnek számít a kliensalkalmazás kéréseit kezelő webszerver, valamint a CAFF formátumú fájlokat menedzselő komponens, ami CAFF parser segítségével dolgozza fel a feltöltött fájlok tartalmát. Továbbá, ebbe a kategóriába tartozik az authentikációt és authorizációt megvalósító komponensünk és az adatok kezeléséért felelős assetünk is, amely közvetlen az adatbázissal kommunikál.

 ## **Támadó modellek meghatározása**

 A threat assessment második lépéseként azonosítjuk az elkészülendő rendszer komponenseinek, a rendszert alkotó assetek potenciális gyengeségeit és a lehetséges veszélyforrásokat. Utóbbi rendszerezéséhez a Microsoft STRIDE keretrendszert használjuk, melynek elemeit vesszük sorra az alábbiakban. Egyes elemekhez példaként támadási szcenáriókat (abuse case-ek) is felsorolunk.

### **Spoofing (Megszemélyesítés)**

Az ezzel kapcsolatos veszély elsősorban az, hogy egy külső szereplő, másnéven támadó, egy hiteles felhasználónak adja ki magát, az ő fiókját használva műveleteket végez a rendszerben. Ilyen támadási szcenáriók (abuse case) lehetnek például:

* CAFF fájlok letöltése
* CAFF Fájlok törlése
* Felhasználók adatainak megváltoztatása
* Más nevében hozzászólások írása
* Hozzászólások eltávolítása
* Felhasználói fiókok törlése

Ide sorolható az az eset is, hogy egy adott támadó nem egy adott felhasználót személyesít meg, hanem egy adott komponensét a rendszernek, a tervezéskor erre is gondolni kell.

### **Tampering (Hamisítás)**

Hamisításról, akkor beszélünk, ha egy adott támadó a komponensek közti kommunikációt támadja, az adatbázisban valótlan adatot juttat, meglévő adatot illegálisan módosít. 

### **Repudiationing (Tevékenységek letagadása)**

A rendszerünket úgy kell kialakítani, hogy az egyes elvégzett műveletekről egyértelműen be tudjuk azonosítani, hogy ki hajtotta végre azokat. Ennek kiemelt jelentőssége van az adminisztrátor szerepkörrel rendelkező felhasználók esetén, mivel a rendszerben tárolt adatokat szabadon módosíthatják és törölhetik, így több kárt tudnak okozni, mint egy belépett felhasználó.

### **Information disclosure (Információ szivárgás)**

Információszivárgásról akkor bezsélünk, ha egy támadó hozzájutott valamilyen a rendszerben tárolt adathoz. Ennek elkerülése miatt biztosítani kell, hogy mindig csak a szükséges adatokat továbbítjuk az egyes komponensek között, azok kommunikációs csatornáját elérhetetlenné tesszük mindenki, beleértve a felhasználók számára is.

### **Denial of service (Szolgáltatás-megtagadás)**

Szolgáltatásmegtagadás alapú támadások során a támadó a rendszert, vagy annak valamely komponensét olyan szinten terheli, hogy azt a tényleges felhazsnálók nem érik el. Ilyen támadási szcenáriók (abuse case) lehetnek például:

* Nagyon sok kérés egyidejű küldésével terheli a rendszert és annak erőforrásait (DDos attack), ezt folytatja amíg a szolgáltatás telejsen elérhetetlenné nem válik.
* Nagy mennyiségű helytelen adattal feltölti a támadó a rendelkezésre álló tárhelyet, így azta  rendszer nem tudja a továbbiakban használni.

### **Elevation of privilege (Jogosultsági szint emelése)**

Ezen fajta támadás lényege az, hogy a támadó valahjogy eléri, hogy az általa használt felhasználó magasabb szerepkörbe kerüljön, ezzel a nagyobb jogosultsági körrel, pedig más támadásokra is emgteremti a lehetőséget. Jelen alkalmazásban ez azt jelenti, hogy a felhasználó eléri, hogy adminisztrátor szerepkörbe kerüljön, amjd ezt kihasználva láthatja és módosíthatja a rendszerben szereplő összes adatot.
    
# Tesztelési terv

Annak érdekében, hogy biztosítsuk az elkészült szoftver megfelelését az eddig leírt funkcionális, valamint biztonsági követelményeknek, különböző tesztelési módszereket tervezünk alkalmazni. A projekt komponensei különböző keretrendszereket használnak, így ezekhez mind különböző tesztelési technológiák érhetők el.

Keretrendszertől függetlenül a projekt minden részére alkalmazható a manuális code review módszere. A megírt kódot informális ellenőrzésnek vetjük alá, melyet olyan személy végez, aki nem vett részt közvetlenül az adott kódrészlet létrehozásában.

## A natív modul tesztelése

A C++ nyelven írt kód ellenőrzésére automatikus statikus analízis eszközöket használunk. (pl: SonarLint, CppCheck) Ezek futtatása a fejlesztési folyamat részeként történik, közvetlenül a fejlesztőeszközbe integráltan. Gyakori memória kezelési hibák detektálásának céljából a fordító beépített address sanitizer funkcióját alkalmazzuk. Mélyrehatóbb elemzés fuzzer eszköz alkalmazásával történik.

## Az ASP.NET szerver tesztelése

A C# kódot automatikus statikus analízisnek vetjük alá, a fejlesztőeszközbe integrált eszközök segítségével. (pl: SonarLint) A funkcionális követelmények teljesülését unit tesztek készítésével ellenőrizzük.

## A Flutter mobil kliens tesztelése

A Dart kódon automatikus statikus analízist végzünk, a Dart SDK beépített linter funkcióinak felhasználásával. A funkcionális követelmények teljesülését manuális, informális end-to-end tesztelés által ellenőrizzük.

# Architektúra tervek

## A rendszer architektúrája

![Component Diagram](https://user-images.githubusercontent.com/47665690/193909651-ab4f8d55-89bb-4c1b-913d-3dcd4c1a8330.png)

