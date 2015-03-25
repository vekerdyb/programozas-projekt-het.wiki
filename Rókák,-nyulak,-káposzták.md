Ha nem szeretnél JSFiddleben dolgozni, olvasd el ezt: [HTML](https://github.com/vekerdyb/programozas-projekt-het/wiki/HTML-%C3%A9s-JavaScript)

#Rókák, nyulak, káposzták

##Szabályok: 
Jelölje egy 50-szer 50-es táblázat az életteret, ahol egy táplálékláncot alkotó 3 faj (Róka, Nyúl, Káposzta) egyedei élnek. A táblázat elemeinek tartalma 4 különböző állapotot vehet föl. (R (róka), N (nyúl), K (káposzta) és 0 (üres).) 

Az életteret jelentő NxM-es táblázat megadott arányú (kezdeti állapot beállítása), de véletlen feltöltése után következhetnek a szimulációs lépések

A szimulációs lépés során vizsgáljuk egy véletlen pozíció, és szomszédainak állapotát.

1. Ha a pozíción 0 van, K-ra változtatjuk (nő egy káposzta)
1. Ha a pozíción K van és a szomszédos mezőn N, akkor a K-t N-re változtatjuk (van táplálék, szaporodnak a nyulak)
1. Ha a pozíción N van és a szomszédos mezőn K, akkor a K-t N-re változtatjuk (van táplálék, szaporodnak a nyulak)
1. Ha a pozíción N van és a szomszédos mezőn R, akkor az N-t R-re változtatjuk (a róka megeszi a nyulat)
1. Ha a pozíción N van és minden szomszédja 0, akkor az N-t 0-ra változtatjuk (egyedül meghal a nyúl)
1. Ha a pozíción R van és egy szomszédja R, akkor az egyik R-t 0-ra változtatjuk (a rókák harcolnak)

## Feladat

1. Használd HTML és JavaScript kódot az oldal végéről. A kódot olvasd át, értsd meg mi mit csinál! Kérdezz!
1. Tervezd meg, hogy hogyan fogod felépíteni a megoldásodat, bontsd elemekre!

A szimuláció futtatásához, ha mondjuk a szimuláció egy lépése egy `lepes` nevű függvényben van, akkor a következő kódot tudod használni:

`setInterval(lepes, 1000)` Ahol az első paraméter a futtatandó függvény (ne hívd meg!), a második pedig hogy hány ezredmásodpercenként fusson.

## Egy lehetséges felépítés kezdete (de kitalálhatod a sajátodat is!)
1. Találd ki, hogy hogyan fogod tárolni a életteret! (egy változóban, függetlenül a megjelenítéstől)
1. Írj függvényt az élettér (x,y) koordinátáján található mező értékének beállítására
1. Írj függvényt az élettér (x,y) koordinátáján található mező értékének kiolvasására
1. Írj függvényt, ami elhelyez R rókát, N nyulat és K káposztát véletlenszerűen az élettérben 
1. Írj függvényt, ami kirajzolja az aktuális életteret a képernyőre!
1. ...

## Alap kód
JS Fiddle: http://jsfiddle.net/kayk6wzc/

Vagy offline munkához mentsd ezeket egy mappába:

`roka.js`:
```js
// Globális változó a canvas context tárolásához
var k;

/** Létrehoz egy canvas-t, hozzáadja a html bodyhoz, és a globális k változót beállítja a context-re
*
* @param szelesseg - a vászon kívánt szélessége (pixelben)
* @param magassag - a vászon kívánt magasssága (pixelben)
**/
function vaszontKeszit(szelesseg, magassag) {
  var vaszon = document.createElement("canvas");
  vaszon.width = szelesseg;
  vaszon.height = magassag;
  vaszon.style.border = "1px solid black";
  document.body.appendChild(vaszon);
  k = vaszon.getContext("2d");
  console.log("Vászon beállítva.");
}

/** Egy négyzetet rajzol a vászonra
 *
 * A canvas (0, 0) koordinátája a bal felső sarok! x jobbra, y balra nő.
 *
 * @param x - a bal felső sarok x coordinátája
 * @param y - a bal felső sarok y coordinátája
 * @param meret - a négyzet mérete
 * @param szin - a négyszet színe. lehetséges értékek: http://www.w3schools.com/html/html_colornames.asp,
 *               vagy hexa RGB kód
 */
function negyzet(x, y, meret, szin) {
  // kitöltő szín
  k.fillStyle = szin;
  // a négyzet
  k.fillRect(x, y, meret, meret)
  console.log("Négyzet kirajzolva: x:", x, "y:", y, "meret:", meret, "szín:", szin);
}

// Ezek lefutnak betöltéskor:
vaszontKeszit(300, 300);
negyzet(20, 40, 10, "green");
```
`index.html`:
```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>Rókák</title>
        <link link rel="stylesheet" type="text/css" href="index.css">
    </head>
    <body>
        <script src="rokak.js"></script>
    </body>
</html>
```

`index.css` (opcionális):
```css
body {
    display: flex;
    height: 95vh;
    width: 95vw;
    -webkit-justify-content: center;
    -webkit-align-content: center;
    -webkit-align-items: center;
}
```