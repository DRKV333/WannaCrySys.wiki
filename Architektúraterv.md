# Bevezetés

A projekt célja egy online "áruház" rendszer megvalósítása, mely CAFF formátumú animált képfájlok megosztását teszi lehetővé. A felhasználók regisztráció, illetve bejelentkezés után CAFF fájlokat töltenek fel, egy, a képhez rendelt cím megadása mellett. A felhasználók kereshetnek cím alapján az összes, a rendszerbe feltöltött CAFF fájl között. Ezeket a fájlokat a felhasználók letölthetik, valamint megjegyzéseket fűzhetnek hozzájuk. Egy CAFF fájl címét csak annak feltöltője módosíthatja, aki a CAFF fájlt ki is törölheti. A megjegyzéseket módosíthatja, vagy kitörölheti azok írója.

A rendszer rendelkezik még egy adminisztrátor felhasználóval is, aki bármilyen erőforráshoz (CAFF fájlok, megjegyzések) hozzáférhet, mintha azok feltöltője/tulajdonosa lenne.

Az online áruházat a felhasználók egy Flutter alapú mobil kliens segítségével érhetik el, mely REST API-n keresztül, egy ASP.NET Core-ban megvalósított szerverrel kommunikál. A rendszer részét képezi még egy natív, C++ nyelven írt komponens is, mely előnézeti képeket generál a feltöltött CAFF fájlokból, melyek a szerveren keresztül elérhetőek a kliens számára. A kliens megjeleníti az előnézeti képeket a felhasználó számára. A szerver a feltöltött adatokat egy MSSQL adatbázisban tárolja. Kivételt képeznek ez alól a CAFF fájlok, illetve azok előnézeti képei, melyek a fájlrendszerben kerülnek tárolásra, az adatbázis ezekről csak metaadatokat tartalmaz.

## A felhasználók által elérhető funkciók

* Regisztráció
* Bejelentkezés
* CAFF fájl feltöltése (a cím megadása mellett)
* CAFF fájl törlése
* CAFF fájl címének módosítása
* Keresés az összes CAFF fájl között cím alapján
* CAFF fájl letöltése
* CAFF fájlhoz megjegyzés fűzése
* Megjegyzés törlése
* Megjegyzés módosítása

![usecases](https://user-images.githubusercontent.com/30904009/192114731-7845dd7a-67f5-40a5-b2eb-e1c1336e54fe.png)