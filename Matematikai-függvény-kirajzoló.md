Ha nem szeretnél JSFiddleben dolgozni, olvasd el ezt: [HTML](https://github.com/vekerdyb/programozas-projekt-het/wiki/HTML-%C3%A9s-JavaScript)

# Matematikai függvény kirajzoló

Ebben az összetett feladatban egy matematikai függvény kirajzolót fogunk elkészíteni. 

## Előkészületek

Ha JsFiddleben dolgozol, kattints ide: http://jsfiddle.net/tstkktcc/

Ha offline szeretnél dolgzni, itt eléred a három fájlt, amire szükséged lesz, ezeket mentsd el egy tetszőleges mappába. https://github.com/vekerdyb/programozas-projekt-het/tree/master/fuggvenyek

Olvasd el a JavaScript kódot, értsd meg melyik rész mit csinál.

Játssz a megadott függvényekkel, rajzolj ki pontokat, vonalakat, készíts modern művészeti alkotásokat!

## 1. A koordináta-rendszer
Rajzol ki a vászon közepére egy x (vízszintes) és egy y (függőleges) tengelyt. Ez két egyenes vonal legyen, a vászon teljes szélességében/magasságában, középen.

## 2. A legegyszerűbb függvény: állandó érték (konstans)
A matematikában a függvényeket mindig úgy határozzuk meg, hogy azt mondjuk, "minden x értékre számítsuk ki y értékét, egy adott szabály szerint" (remélem matek tanárok ezt nem olvassák).

A legegyszerűbb ilyen szabály, hogy y értéke (x-től függetlenül) egy szám, például: 2. Matematikai nyelven: "y = 2". Azaz: menjünk végig minden x értéken, és adott x értéknél, y legyen 2. Ezt hívjuk konstans függvénynek 

Ezt ábrázolni úgy tudjuk, hogy minden adott x értékhez (pl a [-20, 20] as tartományon: -20, -19, ... -1, 0, 1 ... 20) y = 2-nél teszünk egy pontot. Így végül egy egyenest fogunk kapni, ami párhuzamos az x tengellyel, és 2 távolságra van attól.

**Feladat**: a meglévő kódot használva, azt kiegészítve:
* Rajzold ki (neked tetsző, de nem fekete vagy fehér színnel) az y = 21 konstans függvényt.
* Írj JavaScript függvényt, ami tetszőleges értékű konstans függvényt rajzol ki

Figyelj oda arra, hogy mi azt akarjuk, hogy a (0, 0) pont a vászon közepén legyen, de a valódi (0, 0) pont a vászon bal felső sarkában van.