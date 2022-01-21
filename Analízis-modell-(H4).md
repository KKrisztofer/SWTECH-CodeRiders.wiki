# Analízis modell
## Bevezetés
***
## Kezdeti osztálydiagram
### Osztálydiagram
![](https://github.com/KKrisztofer/SWTECH-CodeRiders/blob/main/NewOsztalydiagram2.png)
[Megnyitás új lapon](https://github.com/KKrisztofer/SWTECH-CodeRiders/blob/main/NewOsztalydiagram2.png)
### Osztályok felsorolása
* MainMenu : a megjelenítésért felelős
* LoadingSreen : betöltési képernyő, a main menu leszármaztatottja
* LoginSreen : bejelentkezés panel, a loading screen leszármaztatottja
* Order : feladata a rendelés, a main menu leszármaztatottja
* NewOrder : új rendelő felvétele, az order leszármaztatottja
* RegisteredOrder : a regisztrált rendelők tárolása, az order leszármaztatottja
* Ingredient : alapanyag hozzáadása, a main menu leszármaztatottja
* Product : termék hozzáadása, a main menu leszármaztatottja
* Menu : menu kiválasztása, a main menu leszármaztatottja
* ReadXML : beolvassa a fájlokat,amit majd később a program meghív
* Termékek,rendelések,vendegek,felhasználók,alapanyagraktár,menük, adatok, maindata,readrealXML,alapanyaok : Az adatbázis feldolgozásának részei, ReadXML-nek a leszármaztatottjai
### Szekvenciadiagram
#### Bejelentkezés
![](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/sd_bejelentkezes.png)

[Megnyitás új lapon](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/sd_bejelentkezes.png)
#### Rendelés leadás
![](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/sd_rendelesleadasv3.png)

[Megnyitás új lapon](https://raw.githubusercontent.com/KKrisztofer/SWTECH-CodeRiders/main/sd_rendelesleadasv3.png)