# Analízis modell
## Bevezetés
***
## Kezdeti osztálydiagram
### Osztálydiagram
![](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/blob/main/NewOsztalydiagram2.png)
[Megnyitás új lapon](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/blob/main/NewOsztalydiagram2.png)
### Osztályok felsorolása
* Vendeg: A vendég osztály az összes vásárló és ügyfél adatait tartalmazza és íratja ki a felhasználó számára.
* Rendeles: A rendelés osztály az egyes rendelések adatait tartalmazza, továbbá azok módosítását.
* Termek: A cégnél előforduló összes termék adatait tartalmazza. A Raktar osztály leszármazottja.
* Felhasznalo: A felhasználó tartalmazza a cégnél dolgózó emberek adatait, továbbá itt is lehet rendeléseket kezelni és fizetni.
* Szakacs: A rendelések státusza érhető el, változtatható meg. A Felhasznalo osztály leszármazottja.
* Futar: A rendelések kézbesítésével kapcsolatos adatokat tartalmaz. A Felhasznalo osztály leszármazottja.
* Pincer: A vendégek rendeléseit kezeli. A Felhasznalo osztály leszármazottja.
* Alkalmazott: A raktárt kezelésért felelős. Nyilvántartást tud lekérni. A Pincer osztály leszármazottja.
* Tulajdonos: A tulajdonos személyt reprezentáló osztály.A Alkalmazott osztály leszármazottja.
* Raktar: A raktározást megvalósító osztály.
* Alapanyag: Alapanyagok egységesítése. A Raktar osztály leszármazottja.
* TermekOsszeallitas: Megadja a menühöz tartozó termékeket.
* AlapanyagOsszeallitas: Megadja a termékhez szükséges alapanyagokat.
### Alrendszerek
***
## Az első alrendszer modellje
### Statikus modell
### Kapcsolatok pontosítása
### Attribútumok azonosítása
### Bázisosztályok keresése
### Dinamikus modell
### Funkcionális modell
### Operációk azonosítása
### Az analízis modell osztálydiagramja
### Az analízis modell osztályainak listája
***
## Mellékletek