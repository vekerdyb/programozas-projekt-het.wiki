Ha nem szeretnél JSFiddleben dolgozni, olvasd el ezt: [HTML](https://github.com/vekerdyb/programozas-projekt-het/wiki/HTML-%C3%A9s-JavaScript)

# Matematikai függvény kirajzoló

Ebben az összetett feladatban egy matematikai függvény kirajzolót fogunk elkészíteni. 

## Előkészületek

Ha JsFiddleben dolgozol, kattints ide: http://jsfiddle.net/tstkktcc/1/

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
* rajzold ki (neked tetsző, de nem fekete vagy fehér színnel) az y = 21 konstans függvényt.
* írj JavaScript függvényt, ami tetszőleges értékű konstans függvényt rajzol ki

Figyelj oda arra, hogy mi azt akarjuk, hogy a (0, 0) pont a vászon közepén legyen, de a valódi (0, 0) pont a vászon bal felső sarkában van.

## 3. Lineáris függvények

Eggyel bonyolultabb függvények, ahol y már függ x értékétől, például: y = 2x (ez milyen alakot fog kirajzolni szerinted?), vagy y = 2x + 5 (és ez?).

**Feladat**: a meglévő kódot használva, azt kiegészítve:
* rajzold ki (egy újabb színnel) az y = 2x + 3 lineáris függvényt.
* írj JavaScript függvényt, ami tetszőleges lineáris függvényt rajzol ki

Játssz a vadonatúj függvény ábrázolóddal, nézd meg mi történik, ahogy változtatod x együtthatóját (azt a számot amivel x meg van szorozva a szabályban, a feladatban a 2), vagy a szabad tagot (a másik szám, ami szabadon álldogál, a feladatban a 3), mi lesz ha valamelyiket (vagy mindkettőt) negatívvá teszed, stb.

## 4. Másodfokú függvények

Olyan függvények, aminek a szabályában az x magával is meg lehet szorozva, például: y = x² + 3x + 1.

**Feladat**: a meglévő kódot használva, azt kiegészítve:
* rajzold ki (egy újabb színnel) az y = x² függvényt.
* rajzold ki (egy újabb színnel) az y = x² + 1 függvényt.
* rajzold ki (egy újabb színnel) az y = x² + 2x + 1 függvényt.
* írj JavaScript függvényt, ami tetszőleges másodfokú függvényt rajzol ki

Játssz! Nézd meg mi történik, ahogy változtatod az együtthatókat és a szabad tagot!

## 5. Trigonometrikus függvények

A trigonometrikus függvényekben (vagy szögfüggvényekben) y értéke egy szögfüggvénytől (sin, cos, tan) függ, amiben x a változó. Például: y = sin(x). Vagy: y = 5 * cos(2x) + 5.

JavaScriptben a Math _könyvtárat_ használva tudunk sin-t, cos-t, tan-t számolni: `Math.sin()`, stb.

**Feladat**: a meglévő kódot használva, azt kiegészítve:
* rajzold ki az y = sin(x) függvényt.
* rajzold ki az y = sin(2x) + 10 függvényt.
* írj JavaScript függvényt, ami tetszőleges trigonometriai függvényt rajzol ki

Megjegyzés: JavaScriptben nem csak értékeket és változókat, hanem függvényeket is lehet paraméterben átadni. Egy különleges függvénnyel, a `.apply()`-lal pedig ezeket meg lehet hívni.

Példa:
```js
function osszead(a, b) {
  return a + b;
}

function kivon(a, b) {
  return a - b;
}

function osszeadVagyKivon(fuggveny, a, b) {
  // a this a belső működéshez kell, részleteire itt most nem térünk ki, de fontos, hogy ott legyen, anélkül nem fog működni!
  // Figyelj arra, hogy a második paraméter egy tömb, ami meghívott függvény paramétereit tartalmazza sorban.
  return fuggveny.apply(this, [a, b]);
}

console.log(osszeadVagyKivon(osszead, 1, 2));
console.log(osszeadVagyKivon(kivon, 1, 2));
```

Erre ebben a feladatban nem biztos hogy szükséged lesz, de ha ennek a segítségével oldod meg, akkor egy sokkal általánosabb, több esetben is felhasználható megoldásod lesz.

# Gondolkodni való
Tudnál írni egy tetszőleges függvény kirajzolót?

Ami például kirajzolná az y = 2x² + cos(x) - x + 12 függvényt?

Vagy az y = x² + 3x² + 52x - 15 + 3x - 12x² függvényt?

Hogyan? Milyen megkötéseket tennél?