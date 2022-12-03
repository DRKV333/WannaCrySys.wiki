# Tesztelés
## Backend
A backend szolgáltatás teszteléséhez számos eszközt használtunk. A backend által generált swagger leíró segítségével manuálísan teszteltük a végpontok elvárt viselkedését. Emellett integrációs teszteket készítettünk amivel az alapvető elvárt viselkedéseket teszteltük automatizált tesztek segítségével. Végül pedig statikus ellenőrző eszközt használtunk a kódminőség és esetleges biztonsági kockázatok felméréséhez.

### Integrációs tesztek
A backend szolgáltatás automatizált teszteléséhez integrációs teszteket készítettünk. Az integrációs tesztek futtatásához egy teszt felhasználó kerül felvételre az adatbázisba, amelyen a tesztelés egyes műveletei végrehajtódnak. A tesztek készítése során számos hiba előkerült a backend szolgáltatásban, melyek azonnal javításra kerültek. A tesztek futtatását követően az alábbi képen látható végeredményt láthatjuk:

![IntegraciosTesztek](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/test-backend-integration-tests.png)

### Swagger
A fájl kezelésével kapcsolatos műveletek tesztelését a backend által generált swagger leíró segítségével teszteltük manuálisan. A tesztelés során több eshetőséget is kipróbáltunk, a tetszőleges fájlműveletek sorrendjeinek felcserélésével.

### SonarQube
A biztonság és a kódminőség teszteléséhez SonarQube statikus analízis eszközt használtuk. A SonarQube első futtatását követően az alábbi eredményt adta:
![SonarBeforeFix](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/test-backend-sonar-qube-before-fix.png)

A SonarQube által jelzett 2 biztonsági hibát kijavítottuk, majd ezt követően néhány major halmazba tartozó fontosabb code-smell is javításra került. Ezt követően a következő kimenetet kaptuk a SonarQube újrafuttatásával:
![SonarAfterFix](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/test-backend-sonar-qube-after-fix.png)

A SonarQube lefuttatása után látható, hogy az analízis jelez még code-smell hibákat, azonban ezek főként fals pozitívak vagy biztonság és működés szempontjából egyáltalán nem relevánsak.

## Frontend
A frontend alkalmazás esetében a [Tervezés](https://github.com/DRKV333/WannaCrySys/wiki/Tervezés) részben leírtak alapján automatikus statikus analízist végeztünk a Dart SDK beépített linter funkcióinak felhasználásval.

Fontos megemlíteni, hogy fejlesztőkörnyezetként a Google által fejlesztett Android Studiot használtuk, a Dart és Flutter pluginokat kellett telepítenünk. Ezen kívül egyéb teendőnk nem volt, ugyanis a pluginban található `Dart Analysis` úgy lett beállítva, hogy a jelentősebb hibákat (szintaktikai hiba), figyelmeztetéseket (const használata ott, ahol lehetséges; nem használt importok) jelezze a fejlesztő felé.

![Dart Analysis](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/test-frontend-dart-analysis.png)

Hasonló eredményt érhetünk el a `dart analyze` parancs kiadásával.

![output of the command "dart analyze"](https://raw.githubusercontent.com/DRKV333/WannaCrySys/master/doc/test-frontend-dart-analyze-command.png)