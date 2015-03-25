#Róka-nyúl-káposzta:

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

## Egy lehetséges felépítés kezdete (de kitalálhatod a sajátodat is!)
1. Találd ki, hogy hogyan fogod tárolni a életteret!
1. Írj függvényt, ami a az életteret ábrázoló "vászon" (canvas) `x`, `y` coordinátájára `szin` színű, 10x10 pixel nagyságú négyzetet rajzol!
1. Írj függvényt az élettér (x,y) koordinátáján található mező értékének beállítására
1. Írj függvényt az élettér (x,y) koordinátáján található mező értékének kiolvasására
1. Írj függvényt, ami elhelyez R rókát, N nyulat és K káposztát véletlenszerűen az élettéren
1. ...