# Software követelmény specifikáció
## Bevezetés
***
## Áttekintés

A keretrendszerünket vendéglátóipari egységek fogják igénybe venni. A kiszolgálás és a háttérben folyó munka hatékonyságának növelése a célunk, ezért egy rendszerbe integráljuk az összes szükséges funkciót.

A rendszer tehát összefogja és összhangban tartja a dolgozók munkáját, hogy az megfelelően hatékonyan tudjon működni. A rendszernek egy-egy változatához, akár applikáció formájában, a személyzet valamennyi tagjának hozzáférése van. A legtöbb funkció funkcionális, a megrendelő dönti el, melyiket akarja alkalmazni és melyiket nem.

Egy vendéglátó keretrendszer egyik legfontosabb funkciója a vendégek igényeinek/rendelésének rögzítése. Általában a legtöbb helyen ez még mindig papír alapon történik. Mi ezt a funkciót az asztali és a mobilos applikációnkba implementálva hozzuk létre, így akár egy pincér, helyben az asztalnál is rögzíteni tudja a vendég kívánságait, illetve ha a hely adottságai ezt igénylik, asztali alkalmazásunkkal a pultnál kiszolgáló személyzet is fel tudja venni a rendelést. Ez a folyamat történhet még online formában is, amennyiben a vendéglátó hely biztosít házhozszállítást és igénybe veszi ezt az extra szolgáltatásunkat. A kiszolgálás idejének csökkentése érdekében a konyhában egy kijelzőn jelennek meg a felvitt rendelések.

Nemcsak hogy a megrendelőnk tudja személyre szabni magának a rendszert, de az ő alkalmazottai is. Ugyanis a személyzet tagjainak külön fiókot biztosítunk, ami egyrészt elősegíti a visszakövetés lehetőségét, másrészt az alkalmazottak saját munkájukhoz igazítva tudják beállítani az egyes funkciókat. Például egy szakács igénybe tudja venni a recept funkciót, tehát a konyhában a kijelző a rendelés beérkezésekor akár a hozzávalókat is kiírja.

A futárok mobil applikáción keresztül kapják az értesítést, ha készülniük kell megrendelés kézbesítésére. Több futár esetén a rendszer aktívan ellenőrzi az útvonalakat és a címeket optimalizáltan osztja ki a futárok között. Ezen felül még szeretnénk létrehozni a "feedback" funkciót, ami egy visszajelzést ad a kézbesítés várható idejéről. Ennek működését a következőképp kell elképzelni: A rendszer gyűjti az információkat a különböző futárok „teljesítményéről”, ami alapján a rendelés rögzítésekor számol egy várható értéket. Ha az személyzet által történik a rögzítés (telefonos rendelés alatt), akkor a hívást fogadó fél rögtön tudja tájékoztatni az ügyfelet, ha online formában történik, akkor pedig még a megerősítés előtt tájékoztat a rendszer a várható kézbesítési időről.

A keretrendszerünkbe implementáljuk a raktár nyilvántartás funkciót. A raktár állapotát a mobil applikáción is lehet követni. Különböző beállítást lehet elvégezni e-funkción belül. Be lehet állítani hogy figyelemfelhívó értesítést küldjön, ha egyes termékek kezdenek elfogyni. A raktárban nyilvántartott termékekből bevásárlólistát lehet létrehozni checklist formájában. A termékek külön kategóriába tartoznak, két nagy kategória van, a viszonteladói és az alapanyag. Az alapanyagokból egy külön terméket lehet összeállítani, ami azért fontos, mert a rendszer ismerni fogja, hogy miből mennyit tartalmaz. Tehát ha eladásra kerül egy olyan termék, amit a szakács készít el, akkor is helyesen fogja annak az összetevőit levonni a nyilvántartásból.

***
## A rendszer funkciói
***
## Használhatóság
 
  - Rendszerünk letisztult, így a rendszer hatékony használatához egy kezdő felhasználónak 2-3 óra, még egy haladó felhasználónak 5-15 percre van szüksége a korszerű használathoz.
  - Egy átlagos felhasználó a jelenlegi módszerrel egy tevékenységet akár 2-3 perc alatt el tud sajátítani.
  - Számunkra fontos a hatékony használat, így próbálunk mindent szem előt tartani ami segítség lehet egy kezdő felhasználó számára.
  - Mindazonáltal, ha valakinek nem sikerül használni a rendszert akkor lehetőség nyílik részt venni egy tréningen, ami 8 órát vesz igénybe 10.000Ft ellenében.
  - Célunk az, hogy programunk hasonlítson a többi hasonló alkalmazáshoz, de mi szeretnénk ha több lehetőség is lenne benne, valamint azt is, hogy letisztultabb legyen mindenki számára.
  - Miért minket válasszanak a felhasználók? - Mert nálunk a letisztultabb a felület, valamint rengetek új lehetőséget ajánlunk.
*** 
## Megbízhatóság

  - Nyitvatartásunk folyamán 100%-ban rendelkezésre áll rendszerünk, ebédidőben bizonyos időszakokban a rendelkezésre állásunk 90%.  A karbantartásokat éjszaka szoktuk intézni, ezzel elkerülve az esetleges kellemetlenségeket.
  - Mint mindenhol, ezáltal nálunk is előfordulhatnak esetleges hibák, de legrosszabb esetben is ilyen csupán 9 havonta történik velünk.
  - Hiba felbukkanása esetén szakembereink rögtön elkezdik a reparálás, maximum fél órán belül a hiba eltűnik.
***
## Teljesítmény

  - Legtöbb munkanapon ügyfélszolgálatunk elérhető, így telefonon való hívás esetén rögtön, míg email-ben feltett kérdéseikre fél órán belül adunk választ minden kedves ügyfelünknek.
  - Rendelésleadás és sikeres fizetés után hozzá is látunk az alkalmazáscsomag készítéséhez, ami a [a rendelővel előre megbeszélt](https://github.com/KKrisztofer/SWTECH-CodeRiders/wiki/Software-k%C3%B6vetelm%C3%A9ny-specifik%C3%A1ci%C3%B3-(H3)#v%C3%A1laszt%C3%A1s-alapj%C3%A1n-alkalmazott-szabv%C3%A1nyok-optional-standards) időn belül készül el.
  - Megrendeléstől számított pár órán belül elkezdjük a konfigurálást és a további konzultációkat a rendelővel. Törekszünk a minél pontosabb, és gyorsabb munkára, ezért egyszerre látunk hozzá az alkalmazáscsomag készítéséhez, és beszéljük meg a keretrendszer további funkcióit a rendelővel.
  - Erőforrásaink alapján megbízhatóak vagyunk, a rendszerünk elbír több cég állandó működését még akkor is, ha a azoknál állandóak a rendelések.
***
## Támogatottság
***
## Tervezési korlátozások
***
## On-line dokumentáció és Help rendszer

  - Az asztali és mobilalkalmazáshoz adott [telepítő csomagban](https://github.com/KKrisztofer/SWTECH-CodeRiders/wiki/H2#installáció) szerepel a használati útmutató. A weboldalak használatához pedig nincs szükség online segítségre/útmutatóra, az egyszerű, felhasználóbarát felületük miatt.
  - Ha mégis lenne felmerülő kérdése az ügyfélnek, akkor azt az [ügyfélszolgálatunkon](https://github.com/KKrisztofer/SWTECH-CodeRiders/wiki/H2#installáció) (telefonon vagy emailben) fel tudja tenni, valamint ugyanitt tudják ügyfeleink jelezni igényüket a [tréningre](https://github.com/KKrisztofer/SWTECH-CodeRiders/wiki/Software-követelmény-specifikáció-(H3)#használhatóság).
***
## Felhasznált kész komponensek

  - Az asztali alkalmazás értesítését (új rendelés esetén) **_ingyeneses felhasználható_** [hang](https://pixabay.com/sound-effects/) jelzi.
    - Teljesen ingyenes a kereskedelmi használat is, még a tulajdonos megnevezése, forrás megjelölése [sem szükséges](https://pixabay.com/service/license/). 
  - Egy **_nyílt forráskódú_** [mobilalkalmazást](https://github.com/obolsh/android-gps-navigator) használunk fel a futároknak fejlesztett applikációban.
***
## Interfészek
### Felhasználói interfészek
### Hardware interfészek
### Software interfészek
### Kommunikációs interfészek
***
## Alkalmazott szabványok

A program fejlesztése során be kell, hogy tartsunk egy-pár fontos **előírást**, hogy maga az elkészült alkalmazáscsomag az előírt kötelező-, továbbá a csapatunk és a felhasználók által választott **szabványoknak megfelelő** legyen.

### Kötelező szabványok (Mandatory Standards):

  - Minden egyes, a rendszerünkbe felhasználót, legyen az a regisztrált szervezet alkalmazottja, vagy a szervezet ügyfele, adatait kezeljük. A gyorsabb és hatékonyabb adatkezelés érdekében az összes adatot jól védett adatbázisokban tároljuk. A pontos és biztonságos adatkezelést törvény is előírja, így harmadik félnek nem adunk adatokat át, csak abban az esetben, ha az adat tulajdonosa (az előbb írt felhasználó) bele nem egyez, hogy adatait további, harmadik fél kezelhesse. Ez a harmadik fél lehet a rendszerünk egy másik regisztrált szervezete, vagy külső, tőlünk független adatkezelő cég.
  - Az alkalmazás nem tartalmazhat bármiféle vírust, malware-t, felhasználó eszközét bármely módon károsító szoftvert. Az alkalmazáscsomagunknak biztonságosnak kell lennie a felhasználó számára a zavartalan működés érdekében.
  - Az alkalmazáscsomagnak meg kell felelnie az adott platform előírásainak. Például a mobil applikációnknak meg kell felelnie a Google és az Apple által előírt követelményeknek, legyen ez felhasználói design, vagy további megrendelői igények.

### Választás alapján alkalmazott szabványok (Optional Standards):

  - Fejlesztés során a fejlesztői csapat kizárólag fejlesztésre szánt alkalmazásokkal fogja felépíteni az alkalmazáscsomagot. Csapatunk törekszik lehetőleg a legtöbb eszközre való optimalizálásra.
  - Törekszünk a rendelő és a csapatunk által előre megbeszélt és kitűzött, fejlesztésre és tesztelésre szánt határidő betartására. Ha ez mégsem sikerül, a rendelőt időben értesítjük, és a határidő újabb megbeszélését kérjük.


***
## Mellékletek