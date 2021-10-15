## A feladat célja

A feladat egy olyan online áruház elkészítése, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftverrel szemben elvárás, hogy a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. További elvárás, hogy a teljes rendszer tartalmazzon HTTP(S) protkollon elérhető távoli szolgáltatást, valamit az ahhoz tartozó webes klienst. A rendszerrel szemben támasztott követelmény, hogy a felhasználók belépés után képesek legyenek CAFF fájlt feltölteni, letölteni, a fájlok között keresni, illetve a fájlokhoz megjegyzést hozzáfűzni. A rendszerben kell hogy legyen adminisztrátor felhasználó, aki a felhasználók adatait láthatja, illetve az összes fájl adait módosíthatja, törölheti.

A wikipédia oldalak ezen rendszer architektúra terveit fektetik le és kiemelt figyelmet szentelnek a rendszer biztonsági követelményeire. A biztonsági követelmények és a szükséges biztonsági funkcionalitások meghatározásához a threat modelling eljárást használjuk. Az architektúra terveket UML diagramok formájában dokumentáljuk.

### A rendszer által használt formátumok

#### CAFF fájlformátum
 * Tömörítés nélküli animáció formátum
 * CIFF képek tárolására alkalmas
 * Az animációhoz tartozó metaadatokat tárolja
 * Példa fájlok a teszteléshez
### CIFF fájlformátum
 * Tömörítés nélküli képformátum
 * Pixel információkat tartalmaz
 * A képhez tartozó metaadatokat tárolja
