## Docker
A backend szolgáltatás teljes beüzemeléséhez készítettünk egy docker-compose fájlt, amely segítségével a frontenden dolgozóknak nem kell beüzemelnie a teljes backend szolgáltatást lokálisan. A backend szolgáltatás docker-compose fájl segítségével, egy parancs kiadásával könnyen deployolható, ami rendkívül leegyszerűsítette a frontenden dolgozó fejlesztők számára a backend szolgáltatás telepítését. Az asp.net alkalmazás dockerizálásához szükség volt egy Dockerfile elkészítéséhez, amiben azt definiáltuk, hogy a teljes alkalmazás build folyamatát, hogy kell elvégezni. Miután az alkalmazás lefordult, ezt követően az alkalmazást fel kell másolni a konténerbe, majd engedélyezni a megfelelő (HTTPS) port-ot, hogy az alkalmazást használni lehessen, a megfelelő url-en.

Az docker folyamat build és deploy szakasza összevonható egy parancsá, ami így néz ki: <strong>docker-compose up --build</strong>. A https protokoll engedélyezéséhez kevés módosítást kellett végrehajtani a backenden, valamint a Dockerfile-ban. Az alábbi ábrán a docker-compose build folyamatának kimenete látható:

![docker-compose-build](https://user-images.githubusercontent.com/61682207/205412233-3f3d2997-86f7-4c8f-90a4-4085368fcd9b.PNG)

A docker-compose up parancs futtatása után a backend szolgáltatás hozzácsatlakozik az adatbázishoz és működésre kész:

![docker-desktop](https://user-images.githubusercontent.com/61682207/205412596-12418240-b0c3-47bc-9fdf-4c0bee389760.PNG)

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

![Autentikációs felület](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/client-auth-screen.png)

#### **Főoldal**
Az autentikációt követően a felhasználó a főoldalra kerül. Itt találja az eddig feltöltött CAFF fájlokat, amikre tud szűrni is.

<!-- TODO: kibővítés, kép az oldalról -->

A felhasználó az oldal bal felső sarkában található profil ikonnal a profilja oldalára, a jobb felső sarokban lévő kilépés ikonnal pedig a bejelentkező felületre tud navigálni, a jobb alsó sarokban található úgynevezett `FloatingActionButton` megnyomásával pedig egy új CAFF fájl feltöltésére szolgáló felület hívható elő.

#### **CAFF fájl oldala**

<!-- TODO: dokumentálni, kép az oldalról -->

#### **Profil oldal**
A felhasználónak ezen az oldalon van lehetősége az adatait módosítani. Sikeres módosítást követően a megjelenített adatok automatikusan lefrissülnek.

<!-- TODO: kép az oldalról -->

#### **Új CAFF feltöltése**
Új CAFF fájl feltöltésekor meg kell adni a feltöltendő kép címét, illetve magát a fájlt kiválasztani. Ehhez az alkalmazásnak szüksége van a fájlokhoz való hozzáférés engedélyezésére. Ha nem `.caff` kiterjesztésű fájlt választunk, akkor ezt az alkalmazás egy képernyőn megjelenő hibaüzenettel jelzi a felhasználó számára. Az *Upload* gomb megnyomását követően a program ellenőrzi, hogy a cím mező tartalma megfelel-e a policy-nak és hogy biztosan lett-e kép kiválasztva.

<!-- TODO: kép az oldalról -->