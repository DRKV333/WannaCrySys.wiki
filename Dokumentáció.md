## Docker
A backend szolgáltatás teljes beüzemeléséhez készítettünk egy docker-compose fájlt, amely segítségével a frontenden dolgozóknak nem kell beüzemelnie a teljes backend szolgáltatást lokálisan. A backend szolgáltatás docker-compose fájl segítségével, egy parancs kiadásával könnyen deployolható, ami rendkívül leegyszerűsítette a frontenden dolgozó fejlesztők számára a backend szolgáltatás telepítését. Az asp.net alkalmazás dockerizálásához szükség volt egy Dockerfile elkészítéséhez, amiben azt definiáltuk, hogy a teljes alkalmazás build folyamatát, hogy kell elvégezni. Miután az alkalmazás lefordult, ezt követően az alkalmazást fel kell másolni a konténerbe, majd engedélyezni a megfelelő (HTTPS) port-ot, hogy az alkalmazást használni lehessen, a megfelelő url-en.

Az docker folyamat build és deploy szakasza összevonható egy parancsá, ami így néz ki: <strong>docker-compose up --build</strong>. A https protokoll engedélyezéséhez kevés módosítást kellett végrehajtani a backenden, valamint a Dockerfile-ban. Az alábbi ábrán a docker-compose build folyamatának kimenete látható:

![docker-compose-build](https://user-images.githubusercontent.com/61682207/205412233-3f3d2997-86f7-4c8f-90a4-4085368fcd9b.PNG)

A docker-compose up parancs futtatása után a backend szolgáltatás hozzácsatlakozik az adatbázishoz és működésre kész:

![docker-desktop](https://user-images.githubusercontent.com/61682207/205412596-12418240-b0c3-47bc-9fdf-4c0bee389760.PNG)
