# Rendszertervezés
## Bevezetés
***
## Felhasználói felület
***
## Adatmodellek
### Adatbázis kezelő kiválasztása
### Szemantikai adatmodell
![](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/Adatmodell/ER.png)
[Megnyitás új lapon](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/Adatmodell/ER.png)
### Relációs adatmodell
![](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/Adatmodell/relacios.png)
[Megnyitás új lapon](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/Adatmodell/relacios.png)

A következőkben az egyes táblák magyarázatait írom le.
### Felhasznalok
>Ebben a táblában az ott dolgozók adatait tároljuk. A jogosultság egy idegen kulcs.
### Jogosultsagok
>Különöző előre definiált jogosultságokat tartalmaz ez az adattábla. Azonban azért tettük ezt külön táblába, mert lehetőség van a vendéglátóipari szervezetnek saját jogosultságokat létrehoznia, illetve módosítania a meglévőket. A különböző jogosultságok logikai változóként vannak eltárolva. A rendszer bejelentkezéskor kiolvassa ezeket az értékeket az adatbázisból és ennek függvényében jeleníti meg a felhasználónak az ő jogosultságának megfelelő funkciókat.
### Vendegek
>A vendégek adatainak tárolására szolgál. Csak szállításos rendelésnél történik meg az adatok rögzítése.
### Varosok
>A városok neveit külön táblában rögzízjük a redundancia csökkentésének érdekében.
### Alapanyagok
>Az alapanyagok nevét és azoknak mértékegységét tárolja el, melyekből később termék lesz.
### Termekek
>A termékek adatait tárolja. A típus egy logikai érték, mely ha igaz, akkor az adott termék viszonteladói, ha hamis akkor saját. Ha a termék viszonteladói, nem tartalmaz alapanyagokat. A kategória egy idegen kulcs.
### Menuk
>A termékekből egy menüt lehet létrehozni, ami új árat kap.
### AlapanyagTartalmazas
>Ez egy kapcsolótábla, meghatározza hogy az egyes termékek milyen alapanyagokból állnak és azoknak mennyiségeit.
### TermekTartalmazas
>Ez egy kapcsolótábla, meghatározza hogy az egyes menük milyen termékekből állnak és azoknak mennyiségeit.
### Kategoriak
>A termékek kategóriáit tárolja. Előre definiált kategóriák: Étel, Ital
### AlapanyagRaktar
>Egy idegen kulcs mutat az adott alapanyagra. Ebben a táblában tárolódik el az alapanyagnak a nyilvántartásban szereplő mennyisége. A 'minimum' érték beállítása opcionális. Ha az alapanyag mennyisége ezen érték alá csökken, a rendszer értesítést küld. Az 'utolsoBovites' a legutóbbi bővítésnek a dátumát tárolja.
### TermekRaktar
>Ebben a táblában csak a viszonteladói termékeknek a nyilvántartásban szereplő mennyisége tárolódik. Egy idegen kulcs mutat az adott termékre. A 'minimum' érték beállítása opcionális. Ha az termék mennyisége ezen érték alá csökken, a rendszer értesítést küld. Az 'utolsoBovites' a legutóbbi bővítésnek a dátumát tárolja.
### Rendelesek
>Tartalmaz két idegenkulcsot, melyből a 'vendeg' opcionális. Csak akkor kell megadni, ha szállításos rendelést rögzítenek. A 'kiszolgalo' a felhasználót mutatja, aki a rögzítést végzi. Az 'osszeg' a rendelés végösszege. A 'datum' a rendelés ideje. A 'tipus' egy logikai érték, ha igaz akkor személyes, ha hamis akkor szállításos. Az 'aktiv' rögzítéskor igaz értéket kap, ha a fizetés megtörtént, hamisra vált.
### TermekKeszites
>Ez egy kapcsolótábla. Három idegenkulcsot tartalmaz. Meghatározza hogy melyik rendelésnél, melyik terméket, melyik szakács készíti el.
### RendeltTermekek
>Ez egy kapcsolótábla. Két idegen kulcsot tartalmaz, és egy mennyiséget tartalmazó mezőt. Meghatározza hogy a rendeléshez milyen termékek tartoznak és azok mennyiségeit.
### RendeltMenuk
>Ez egy kapcsolótábla. Két idegen kulcsot tartalmaz, és egy mennyiséget tartalmazó mezőt. Meghatározza hogy a rendeléshez milyen menük tartoznak és azok mennyiségeit.
### Szallitas
>Két idegen kulcsot tartalmaz. Meghatározza, hogy melyik rendelést, melyik futár fogja kézbesíteni. Tárolja a kézbesítési időt is. A kézbesítési időnek és a rendelés rögzítésének idejének különbsége a szállítási idő.
***
### Az adatbázis kezelővel kapcsolatot tartó osztályok
***
## A funkcionális modell kiegészítése