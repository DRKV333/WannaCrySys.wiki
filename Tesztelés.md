# Tesztelés
A backend szolgáltatás teszteléséhez számos eszközt használtunk. A backend által generált swagger leíró segítségével manuálísan teszteltük a végpontok elvárt viselkedését. Emellett integrációs teszteket készítettünk amivel az alapvető elvárt viselkedéseket teszteltük automatizált tesztek segítségével. Végül pedig statikus ellenőrző eszközt használtunk a kódminőség és esetleges biztonsági kockázatok felméréséhez.

## Integrációs tesztek
A backend szolgáltatás automatizált teszteléséhez integrációs teszteket készítettünk. Az integrációs tesztek futtatásához egy teszt felhasználó kerül felvételre az adatbázisba, amelyen a tesztelés egyes műveletei végrehajtódnak. A tesztek készítése során számos hiba előkerült a backend szolgáltatásban, melyek azonnal javításra kerültek. A tesztek futtatását követően az alábbi képen látható végeredményt láthatjuk:

![IntegraciosTesztek](https://user-images.githubusercontent.com/61682207/205407170-b9960f2f-d780-401d-8bce-421f3d45311f.png)

## Swagger
A fájl kezelésével kapcsolatos műveletek tesztelését a backend által generált swagger leíró segítségével teszteltük manuálisan. A tesztelés során több eshetőséget is kipróbáltunk, a tetszőleges fájlműveletek sorrendjeinek felcserélésével.

## SonarQube
A biztonság és a kódminőség teszteléséhez SonarQube statikus analízis eszközt használtuk. A SonarQube első futtatását követően az alábbi eredményt adta:
![SonarBeforeFix](https://user-images.githubusercontent.com/61682207/205409744-cf1fe1fb-0d01-419d-bcb3-c847197ec20a.PNG)

A SonarQube által jelzett 2 biztonsági hibát kijavítottuk, majd ezt követően néhány major halmazba tartozó fontosabb code-smell is javításra került. Ezt követően a következő kimenetet katuk a a SonarQube újrafuttatásával:
![SonarAfterFix](https://user-images.githubusercontent.com/61682207/205410159-cd43aeac-d472-4b7d-8307-1f82d47a247f.PNG)



