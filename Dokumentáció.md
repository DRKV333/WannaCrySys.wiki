Az elkészült rendszer architekturális felépítése az alábbi ábrán látható. A CaffParser aztért nincs feltűntetve, mivel azt a backend, pontosabban a BLL réteg használja, mint külső könyvtárat.

<img alt="Rendszer felépítése" src="https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/system-architecture.png" width="60%">

## **Szerveroldali alkalmazás**

### **Felépítése**

A szerveroldali alkalmazás ASP.NET Core (.NET 6) alapokon készült el, a kliensek számára egy RESTful web API-t publikál, valamint az adatok perzisztens tárolásához egy lokálisan futó SQLServer (19) adatbázist használ. Ahogy a fenti ábrán is látszik, a backend négy jól elkülöníthető rétegből épül fel, ezek:

-   **Application Layer**: Fogadja a kliensek által küldött HTTPS kéréseket, elvégzi az authentikációt és authorizációt, valamint továbbítja a kéréseket a Business Logic Layer-nek. 

-   **Business Logic Layer**: Ebben a rétegben foglal helyet az alkalmazást működtető logika. Alapvető feladata a kérések kiszolgálása, a beérkezett adatok esetleges további validációja.

-   **Data Access Layer**: Általánosan elmondható, hogy az adatok eléréséért felelős, azonban az alkalmazás készítése során `CodeFirst` megközelítést alkalmaztunk, így ez a réteg több felelősséggel is rendelkezik. (lentebb részletezve)

-   **Shared Layer**: Modelleket, szolgáltatásokat nyújt más rétegek számára. Alapvetően ide kerül minden, amit több réteg is hasznosíthat, ezzel elkerülendő a felesleges duplikációt a kódban és csökkentve a hibalehetőségeket.

A publikált végpontok swagger dokumentációja az alábbi képen látható:

![Rendszer felépítése](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/backend-swagger.png)


### **Adatbázis**

Ahogy már fentebb említésre került, `CodeFirst` megközelítést alkalmazunk, emiatt a _DAL_-ban készítettük el entitásainkat, melyek szükségesek az adatbázis séma felépítéséhez. A definiált entitásokat felhasználva egy _CaffShopDbContext_ osztályban konfiguráltuk az egyes entitások közti viszonyokat és megkötéseiket. Ez az osztály, és a benne található DbSet példányok megvalósítják az úgynevezett `repository mintát`. A minta gyakorlatilag távoli objektumok proxy-zását, esetleges cache-elését valósítja meg a CRUD műveletek elérhetővé tételével. Egy DbContext példányt használva mi magunk valósítjuk meg a `Unit of work` mintát, a példány létrejötte és az egyes `SaveChanges` hívások között egy egységnyi munka történik. Az említett DbContext példányokat a _BLL_ réteg beli manager-ek injektálják konstruktoraikban, ezek segítségével érjük el az adatbázist, `LINQ` lekérdezések használatával.

Ennek a megközelítésnek előnye, hogy könnyen követhetők a séma változásai a kiadott migrációkon keresztül. Továbbá úgy állítottuk be az alkalmazást, hogy induláskor (ha az SQLServer elérhető a konfigurált útvonalon) publikálja az adatbázist, vagy ha létezik, akkor frissítse a legújabb migrációval. Valamint, ezzel a publikálási mechanizmussal oldottuk meg azt is, hogy minden egyes indítást követően, ha az adatbázisban nem léteznek, akkor seed-eljük a szükséges szerepköröket (_Administrator_, _User_) és az admin felhasználót (_CaffAdmin_).

Az alábbi képen látható az adatbázisunk felépítése, melyben megtalálhatók egyes automatikusan generált táblák is, melyek a később ismertetett _Microsoft.Identity.IdentityContext_ használata miatt szükségesek:

![DB felépítése](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/backend-db-structure.png)

### **CaffParser integráció**

Az alkalmazás a feltöltött `.caff` kiterjesztésű fájlokból előállít egy képet (`.png`) a korábban készített `CaffParser` segítségével. Az integráció úgy történik, hogy a parser kódjából fordítás után előállítunk egy _DLL_-t, amire a backend hivatkozik, mint külső könyvtár. A használathoz a szerveroldali kódban is definiálásra került a parser által publikált két függvény (`libcaff_makePreview`, `libcaff_getLastError`), amit `DllImport` annotációval ellátva áthívhatunk a nem menedzselt kódba, ha a buildelt _libcaff.dll_ rendelkezésre áll. A `libcaff_makePreview` függvényt meghívva állítjuk elő a képeket, melynek paraméterként a feltöltött fájl és az előállított kép útvonalát adjuk át. Amennyiben az előállítás nem sikerül (korábbi függvény _false_ eredményt ad vissza) az utolsó hibaüzenetet a `libcaff_getLastError` függvény hívásával kérhetjük le.

A parser-ról bővebb információ annak az oldalán érhető el [itt](https://github.com/DRKV333/WannaCrySys/blob/52a2397cd6c659a1b107adaf460e215531da0573/libcaff/README.md).

### **Logolás**

A logolás megvalósítására a [WatchDog](https://www.nuget.org/packages/WatchDog.NET/1.2.0) nuget package-et alkalmaztuk. Ennek használatával logolunk minden beérkezett kérést a kérés tartalmával és a visszaküldött válasszal együtt. Az eszköz elérhető a `szerver elérési útvonala + /warchdog` oldalon, ahova be kell jelentekezni. Ide az admin jogosultságú felhasználónk (_CaffAdmin_) felhasználói adataival léphetünk be. Ez a megoldás a létrejött adatbázisba logol, egy adott log pedig egy hétig elérhető, mielőtt törlésre kerül. Az eszköz használatának nagy előnye, hogy a logok rendszerezetten tárolva vannak és könnyű közöttük keresni. Az alábbi kép a logger felületét mutatja:

![Watchdog felülete](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/backend-watchdog-requests.png)

Példa egy kérésről eltárolt adatokra:

![Watchdog kérés részletek](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/backend-watchdog-request-details.png)

Továbbá, jelenleg ezt a megoldást használjuk arra is, hogy az alkalmazás által dobott hibákat és a kódból indított log üzeneteket (melyeket a `WatchLogger.Log(msg)` hívással hozhatunk létre) eltároljuk, a Watchdog pedig lehetővé teszi, hogy külön felületeken megtekinthessük őket. Példaként a kódból logolt események oldala:

![Watchdog logok](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/backend-watchdog-logs.png)

### **Biztonság**

Az alkalmazás elkészítése során kiemelten figyeltünk a biztonsági kérdésekre, melyek eredményét, illetve az alkalmazott technikákat az alábbi listában ismertetjük:

* Az alkalmazás csak HTTPS kérésekkel elérhető, ha az alkalmazás által publikált HTTP portra küld valaki kérést, az automatikusan átirányítjuk a HTTPS portra.
* Minden beérkezett kérést logolunk az előző pontban ismertetett módon.
* Az authentikációs és athorizációs feladatokat `Microsoft.Identity` használatával oldjuk meg.
* A jelszavakat hashelve és sózva tároljuk az adatbázisban.
* Az általunk meghatározott jelszó policy az alábbiakat definiálja:
  * Minimum 8 karakter hosszúnak kell lennie.
  * Tartalmaznia kell minimum egyet a következőkből: szám, kisbetű, nagybetű, alfanumerikus karakter.
* Az alkalmazás több szerepkört kezel, a funkciókat ezek szerint tudjuk korlátozni.
* Csak olyan kéréseket fogadunk, melyek tartalmaznak egy, a szerver által korábban készített érvényes tokent (JWT), melynek érvényességi ideje korlátozott. (kivéve login és regisztráció)
* A szerver számára küldött bemeneti modelleket validáljuk, ezt többféle módon tesszük meg:
  * Automatikus modellvalidálással: Ha egy végpont összetett típust kap bemenő paraméterként, akkor egy egyszerű validációt végzünk a beérkezett modellre a Data Transfer Object-ek (DTO) mezőire helyezett annotációk segítségével, mely szabályokkal egyszerű követelményeket támasztunk a modellel szemben (kötelező mező, minimum hossz, ..stb). Ha ezen szabályok közül egy nem teljesül, akkor 422-es hibával térünk vissza.
  * Üzleti logika validálása: Ide azon validációkat értjük, melyek az alkalmazás logikáján alapulnak (pl.: Egy caff fájl csak akkor letölthető, ha a belépett user megvette a caff-ot, admin szerepkörben van, vagy ő maga töltötte fel. Csak létező caff-ot lehet lekérdezni. ..stb), ezeket nagyrészt a _BLL_-ben kerülnek validálásra.
* Minden lehetséges szöveges mezőre szabályokat alakítottunk ki a szöveg hosszát illetően, ezek:
  * Caff címe: 8 - 128 karakter lehet
  * Felhasználónév: 8 - 32 karakter lehet
  * Jelszó: minimum 8 karakter
  * Felhasználó neve: 8 - 32 karakter lehet
  * Comment tartalma: 1 - 256 karakter lehet
* A feltöltött fájlok is validálásra kerülnek, először itt a szerveroldalon, majd a `CaffParser` által is, mely főleg a fájl tartalmára fókuszál, míg a szerveroldali validáció az alábbiakat ellenőrzi:
  * A fájl létezik és van tartalma
  * Kiterjesztése `.caff`
  * A fájl mérete nem haladja meg a 32MB-ot
  * Továbbá biztonsági szempontból, azon végpontok, melyek a fájlokat fogadják, csak olyan kéréseket engednek tovább, melyben a kérés törzse (body) nem nagyobb 64MB-nál

### **Docker**
A backend szolgáltatás teljes beüzemeléséhez készítettünk egy docker-compose fájlt, amely segítségével a frontenden dolgozóknak nem kell beüzemelnie a teljes backend szolgáltatást lokálisan. A backend szolgáltatás docker-compose fájl segítségével, egy parancs kiadásával könnyen deployolható, ami rendkívül leegyszerűsítette a frontenden dolgozó fejlesztők számára a backend szolgáltatás telepítését. Az asp.net alkalmazás dockerizálásához szükség volt egy Dockerfile elkészítéséhez, amiben azt definiáltuk, hogy a teljes alkalmazás build folyamatát, hogy kell elvégezni. Miután az alkalmazás lefordult, ezt követően az alkalmazást fel kell másolni a konténerbe, majd engedélyezni a megfelelő (HTTPS) port-ot, hogy az alkalmazást használni lehessen, a megfelelő url-en.

Mielőtt létrehoznánk a konténereket szükség van még a lokális gépen a <strong>dotnet</strong> telepítésére. Ezt követően a HTTPS használatához szükség van egy cert generálásához. Ezt a folyamatot Windows-os környezetben végeztük el a következő parancsok kiadásával:
- <strong>dotnet dev-certs https -ep $env:USERPROFILE\.aspnet\https\CaffShop.pfx -p password</strong> (Cert létrehozása)
- <strong>dotnet dev-certs https --trust</strong> (Cert konfigurálása)
- <strong>dotnet user-secrets -p CaffShop.Server\CaffShop.Server.csproj set "Kestrel:Certificates:Development:Password" "password"</strong> (Application secret konfigurálása)

Ezt követően el lehet indítani a konténereket.

Az docker folyamat build és deploy szakasza összevonható egy parancsá, ami így néz ki: <strong>docker-compose up --build</strong>. A https protokoll engedélyezéséhez kevés módosítást kellett végrehajtani a backenden, valamint a Dockerfile-ban. Az alábbi ábrán a docker-compose build folyamatának 
kimenete látható:

![Docker Compose Build](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/docker-compose-build.PNG)

A docker-compose up parancs futtatása után a backend szolgáltatás hozzácsatlakozik az adatbázishoz és működésre kész:

![Docker Desktop](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/docker-desktop.PNG)

## **Mobil kliens**

### **Technológia**
Kliensként egy Androidos eszközön futtatható Flutter alkalmazást készítettünk. A keretrendszer fejlesztési nyelve a Google által fejlesztett és egyben támogatott Dart. A fejlesztés felgyorsítása, illetve egyszerűbbé tétele érdekében az applikációhoz számos külső könyvtárat használtunk. Ezeket a hivatalos [package repository](https://pub.dev/) segítségével találtuk meg, a `pubspec.yaml` fájlban vannak felsorolva.

### **Struktúra**
Az alkalmazás osztályait funkciójuk szerint rendeztük külön package-ekbe (mappákba):
- **models** - enumok, illetve a backend szerverrel való kommunikálás során küldött/fogadott osztályok
- **network** - a hálózati kommunikációért felelős service-k itt kerülnek felsorolásra
- **providers** - az egyes oldalakhoz tartozó, állapotkezelésért felelős osztályok
- **screens** - az alkalmazás oldalait tartalmazó package
- **utils** - több helyen használatos függvények (pl: validáció), konstansok
- **widgets** - az egyes oldalakon megjelenő kisebb felületelemek (pl: bejelentkezési űrlap, egyedi szövegbeviteli mező).

### **Működés, fontosabb funkciók**
Az alkalmazás a `main()` függvény meghívásával indul. Az `AppWrapper` dönti el, mi legyen a megjelenítendő képernyő. Ehhez meghívásra kerül az `AuthProvider` osztályban található `checkForStoredToken()` metódus, ami -, ahogy a neve is sugallja, - ellenőrzi, hogy van-e érvényes token tárolva a `SharedPreferences`-ben, és ha igen, akkor gondoskodik arról, hogy a felhasználó számára a `HomeScreen`-t jelenítse meg. Ellenkező esetben a felhasználónak autentikálnia kell, így az `AuthScreen` fogadja.

#### **Autentikáció**
A bejelentkezés felhasználónév-jelszó párossal történik. A beviteli mezők a *Login* gomb megnyomásakor validálásra kerülnek, a hibát jelzik a felhasználó számára.

Az *I don't have an account* gombra nyomva a felhasználó a regisztrációs felületre kerül. Itt meg kell adnia a felhasználónevét, a nevét, illetve a jelszavát. A felhasználó ezen adatok közül a későbbiekben csak az utóbbi kettő módosítható. A *Register* gombra nyomva, sikeres validációt és regisztrációt követően a bejelentkezési felület jelenik meg, ahol a megadott adataival el tudja végezni az autentikációt.

<img alt="Autentikációs felület" src="https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/frontend-auth-screen.png" width="40%">

#### **Főoldal**
Az autentikációt követően a felhasználó a főoldalra kerül. Itt találja az eddig feltöltött CAFF fájlokat, amikre tud szűrni is.

<img alt="Főoldal" src="https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/frontend-home-screen.png" width="40%">

A felhasználó az oldal bal felső sarkában található profil ikonnal a profilja oldalára, a jobb felső sarokban lévő kilépés ikonnal pedig a bejelentkező felületre tud navigálni, a jobb alsó sarokban található úgynevezett `FloatingActionButton` megnyomásával pedig egy új CAFF fájl feltöltésére szolgáló felület hívható elő.

#### **CAFF fájl oldala**
A főoldalról egy tetszőleges CAFF kiválasztását követően annak részletes oldalára kerül a felhasználó. Itt láthatja, mikor és ki töltötte fel a fájlt, illetve hányan vették meg eddig. A felhasználónak lehetősége van letölteni a képet, miután megvette azt. Letöltést követően az alkalmazás értesíti `Toast` formájában a felhasználót a fájl elérési útvonaláról. Kommentelésre is van lehetőség. Az admin felhasználók tudják mások kommentjét és feltöltött CAFF-ját is módosítani, nem csak a sajátjukat.

<img alt="CAFF oldal" src="https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/frontend-caff-screen.png" width="60%">

#### **Profil oldal**
A felhasználónak ezen az oldalon van lehetősége az adatait módosítani. Sikeres módosítást követően a megjelenített adatok automatikusan lefrissülnek.

<img alt="Profil oldal" src="https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/frontend-profile-screen.png" width="40%">

#### **Új CAFF feltöltése**
Új CAFF fájl feltöltésekor meg kell adni a feltöltendő kép címét, illetve magát a fájlt kiválasztani. Ehhez az alkalmazásnak szüksége van a fájlokhoz való hozzáférés engedélyezésére. Ha nem `.caff` kiterjesztésű fájlt választunk, akkor ezt az alkalmazás egy képernyőn megjelenő hibaüzenettel jelzi a felhasználó számára. Az *Upload* gomb megnyomását követően a program ellenőrzi, hogy a cím mező tartalma megfelel-e a policy-nak és hogy biztosan lett-e kép kiválasztva.

<img alt="Új CAFF feltöltésének felülete" src="https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/frontend-add-new-caff-screen.png" width="40%">