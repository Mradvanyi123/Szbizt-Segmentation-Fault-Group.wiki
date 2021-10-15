## Threat Assessment

A threat assessment két nagyobb elemből áll össze: assetek azonosítása és assetekre leselkedő veszélek azonosítása. Az azonosításhoz a use-case-ek iteratív elemzése szükséges a biztonsági követelmények figyelembe vétele mellett. A veszélyek megállapításához a STRIDE keretrendszer nyújt segítséget

### Assetek megállapítása

Három assetet különíthetünk el a Threat, Riks, Vulnerability Analysis során:
* Fizikai assetek (hardver elemek)
* Emberi assetek (felhasználók)
* Logikai assetek (adatok, információk tárolása, feldolgozása)

Amint az alábbi ábrán is látható, az általános felhasználó 4 use-case-en belül jelenik meg: fájlok böngészése, fájlok letöltése és feltöltése, illetve megjegyzés írása. Biztonsági követelmények kielégítéséhez azonban a következő use-case-ek is felmerülnek: bejelentkezés, a regisztráció és a személyes adatok módosítása. Az ábra a tevékenységek közötti megkötéseket is ábrázolja: a rendszer használásához a felhasználónak be kell jelentkeznie.

![use-case-user](https://github.com/Mradvanyi123/Szbizt-Segmentation-Fault-Group/blob/ruzinsky_specs1/felhaszanlo_use-case.drawio.png)

A megvalósításhoz szükséges asseteket a use-case-ek alapján állapíthatjuk meg. Szükség lesz fizikai gépekre (szerverekre), amin a szoftver futni fog, illetve a távoli elérést biztosító eszközökre. Emberi assetből egyfélét tudunk meghatározni: a felhasználót.


A logikai assetek meghatározásához a use-case-ek végiggondolása szükséges. Mivel egy online áruházról beszélünk, és minden tevékenység bejelentkezéshez kötött, ezért szükséges egy webszerver és egy autentikációs komponens. Az autentikáció megvalósításához a komponensnek szüksége van felhasználói adatokra, amelyeket adatbázisban tárolunk. Az adatbázisban tároljuk továbbá a feltöltött CAFF fájlokat és a hozzájuk tartozó megjegyzéseket. Ezeket a CAFF fájlokat össze kell kötnünk felhasználói adatokkal és megjegyzés adatokkal.

![use-case-admin](https://github.com/Mradvanyi123/Szbizt-Segmentation-Fault-Group/blob/ruzinsky_specs1/admin_use-case.drawio.png)

Az adminisztrátori use-case-ek a következők: megjegyzés törlése, CAFF fájl eltávolítása, személyes adatok megtekintése. Az összes a bejelentkezéshez kötött use-case. Regisztráció nincs, mivel az csak a kód módosításával érhető el.

### Támadó modell kidolgozása

A modell kidolgozása során figyelembe kell vennünk az egyes assetek potenciális gyenge pontjait és a bennünk rejlő veszélyeket. A veszélyforrások rendszerezéséhez segítséget nyújt a STRIDE keretrendszer:
* Megszemélysítés - spoofing
* Hamisítás - tampering
* Tevékenység letagadása - repudiation
* Információ szivárgás - information disclosure
* Szolgáltatás-megtagadás - denial of service
* Jogosultsági szint emelés - elevation of privilege

Ezek a kategóriák könnyen összerendelhetőek az adatfolyam diagram egyes elemeivel, pl.: információ szivárgás a belső folyamatokra, tárolt adatokra jelenthet veszélyt. Néhány példa abuse case-ekre:
* A felhasználó megpróbálja megtekinteni egy másik felhasználó személyes adatait - ezt csak az adminisztrátor teheti meg.
* A felhasználó megpróbál törölni egy CAFF fájlt vagy megjegyzést, amit nem ő töltött fel - ezt csak a CAFF fájl feltöltője és az adminisztrátor tehetik meg
* A felhasználó megpróbál belépés nélkül CAFF fájlt le-, vagy feltölteni az áruházba - ezt csak belépés után tehetik meg a felhasználók

A belső folyamatok során számolni kell a Megszemélysítéssel is. Ha például az egyes komponensek külön fizikai szerveren vannak megvalósítva (pl. egy külön autentikációs szerver, vagy a CAFF menedzser külön számítógépen van) és a támadó hozzáfér a fizikai gépek közötti hálózathoz, megpróbálhatja megszemélyesíteni egyik vagy másik komponenst.

Hamisítás során a támadó megváltoztathat komponens viselkedést is egy implementációs hiba kiaknázásával. Az adatbázis kompromittálásával hamis adatok kerülhetnek be a tárházba, hamis adatokkal láthatók el a felhasználók.

![folyamatabra](https://github.com/Mradvanyi123/Szbizt-Segmentation-Fault-Group/blob/ruzinsky_specs1/folyamat%C3%A1bra.drawio.png)

### Szükséges biztonsági funkcionalitások

A követelmények kielégítéséhez biztonsági funkcionalitásokat kell megterveznünk. Ezeket a biztonsági követelmények és abuse case-ek elemzésével kaphatjuk meg.

Először is a rendszer használatához autentikációt kell megvalósítani. Ez lehet jelszó, token alapú, vagy biometrikus azonosítás. Mivel egy webáruházról van szó, a legkézenfekvőbb a jelszó alapú autentikáció.

Két felhasználói szerepet különböztetünk meg: általános felhasználó és adminisztrátor. A rendszernek ellenőriznie kell, hogy az adott felhasználó rendelkezik-e a művelet elvégzéséhez szükséges jogosultsággal, pl egy CAFF fájl törlése során, vagy egy felhasználó személyes adatainak megtekintése során. Ehhez szerep alapú autentikációs mechanizmust is szükséges implementálni.

A személyes adatok és jelszavakat védenünk kell illetéktelen hozzáférés és szivárgás ellen. Ezt tárolás és átvitel során titkosítással érhetjük el, a jelszavakat pedig biztonságosan kell tárolni (pl. Hashelve). A felhasználói fiók biztonságának érdekében kidolgozhatunk egy policyt, amely megszabja legalább milyen hosszúnak kell lennie a jelszónak, milyen karaktereket kell tartalmaznia, milyen gyakran cserélje a felhasználó a jelszavát.