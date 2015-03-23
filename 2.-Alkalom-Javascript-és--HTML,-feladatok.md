#A saját honlapunk - HTML

## Egy jobb szövegszerkesztő: Notepad++

Jó dolog a JS fiddle, de vannak dolgok, amik nem működnek benne igazán jól.

Ezért eljött az ideje, hogy a saját gépünkön kezdjünk dolgozni.

Ehhez szükségünk lesz egy jobb szövegszerkesztőre mint, a Jegyzettömb. (Abban is lehetne dolgozni, de a az nem segít nekünk, nincs benne "szintaxis kiemelés"). 

Töltsd le a Notepad++ nevű programot az alábbi linkről: 
http://dl.notepad-plus-plus.org/downloads/6.x/6.7.5/npp.6.7.5.bin.zip

Csomagold ki a zipfájlt, és indítsd el a Notepad++-t.

Írd be, hogy "Szia!", és mentsd el a fájlt az asztalodra egy tetszőleges új mappába, `index.html` néven: 

`Fájl -> Mentés másként -> index.html`

Nyisd meg a fájlt Chrome-mal!

Juhéé, egy weboldal!

## HTML - egy kis kitérő

Ha nem érdekel egyáltalán a HTML, a következő részt átugorhatod (a bagolyig), de azért én erősen javaslom, hogy olvasd át.

A HTML fájl egy egyszerű szöveges dokumentum, amit a böngésző (Chrome, Firefox, Internet Explorer, stb.) "feldolgoz", értelmez, és ez alapján jeleníti meg a tartalmat a képernyődön. A HTML a Hyper Text Markup Language, azaz kb. Szövegen Túli Jelölő Nyelv. Sok értelme nincs, de annyit jelent, hogy a szöveghez amit írsz, hozzáfűzöl további információt (pl: Ez a rész legyen félkövér, ez legyen dőlt, ez a cím, stb.).

Például ha egy HTML fájlba azt írod be, hogy `<strong>félkövér</strong> <em>dőlt</em>` akkor a böngésző ahogy olvassa a fájlt, látja, hogy jön egy `<` és ebből tudja, hogy ez itt nem valami, amit ki kell tenni a képernyőre, hanem valamit csinálnia kell a következő szöveggel... A `strong` elem (angolul: "tag", címke) pedig, mint azt a Chrome tudja, azt jelenti, hogy félkövérré kell tenni a szöveget. Egészen a záró tagig, a ?`</strong>`-ig. (`em` = emphasised, hangsúlyos, kiemelt.)

És ha félkövér dőlt szöveget szeretnénk? A tageket egymásba lehet ágyazni:

`<strong><em>félkövér dőlt</em></strong>`

Amire fontos figyelni, hogy az elemek körülöleljék egymást, amelyiket legutóbb kezdtük azt kell legelőször bezárni. (**Hibás:** `<strong><em>félkövér dőlt</strong></em>`)

Ha kipróbálod a fenti HTML darabot a fájlba beírni, lehet hogy csupa kriksz-kraksz lesz az ékezetes betűkből.

Mindjárt megoldjuk.

A HTML fájloknak egy bizonyos szabványt kell követniük. A szabvány sok szabály összessége, és azért van rá szükség, hogy (elvileg) minden böngészőben ugyanúgy nézzenek ki a dolgok.

Az első szabály, hogy meg kell adni, hogy a HTML nyelv melyik változatát használjuk.

A második, hogy egyetlen `<html></html>` elemben (a nyitó és a záró tag között) kell az egész oldalnak lennie.

És még van körülbelül 500 oldalnyi szabály, itt elolvashatod őket: http://www.w3.org/html/wg/drafts/html/master/

A "Szia" fájl amit az előbb készítettünk, nem felelt meg a szabályoknak, de a böngésző van olyan okos, hogy kitalálja hogy mit akarunk, de a jövőben nem akarunk erre támaszkodni.

A bagoly után találsz egy alap HTML fájlt.

```
 \\\\\\\\\\\\\\\\\\\\\\\\\\\\\
 |||||||||||||||||||||||||||||
 |   "||,,,,. "|" .,,,,||"      ____
 |    .d8888b.   .d8888b.      (    )          _____
/|\  o8'  o '8o o8'o   `8o     |    |         (     )
|||  o8.    .8o o8.    .8o     |    | _______ |     |
      `Y8888P'   `Y8888P'      |    |(       )|     |
     ,||''|| \   / ||''||,     |    ||       ||     |
    ,||   ||, \ / .||   ||,    |    ||       ||     |
    ||     ||  `  ||     ||    |    ||       ||     |
   ,||     '||   ||'     ||,   |    ||       ||     | _
   ||      '||   ||'      ||   |    ||       ||     || \
   ||       |;   ;|       ||   |    ||       ||     ||  '
   ||      ,|     |,      ||   |    ||       ||     ||   '
   ||,    ,||     ||,    ,||   |    ||       ||     ||   |
    ||,  ,|||     |||,  ,||    |    ||       ||     ||   |
    '||,,||||,...,||||,,||     |    ||       ||     ||___|_
      `|||..."|||"...|||'      (____)(_______)(_____)|____|
|%%%%%%%%WWWW%%%%%%WWWW%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%|
`""""""""""3$F""""#$F""""""""""""""""""""""""""""""""""""""""'
           @$.... '$B
          d$$$$$$$$$$:
          ````````````
```

Íme egy alap, szabályos HTML fájl: 
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
	</head>
	<body>
		Szia!
	</body>
</html>
```

Nem kötelező beljebb kezdeni a sorokat, de ajánlott, így könnyebben olvasható.

Mit csinál a fájl?

1. sor megmondjuk böngészőnek, hogy mi a HTML 5ös verzióját, a legújabbat használjuk
2. sor elkezdődik a HTML tartalom
3. sor elkezdődik a HEAD rész, amiben mindenféle leíró jellegű dolgot közölhetünk, például azt, hogy szeretnénk, ha nem csak az angol ábécé betűi jelennének meg rendesen
4. sor bezárjuk a HEAD részt
5. sor most jön a fontos rész: a BODY, ahol a megjelenítendő tartalom van
6. sor kiírjuk hogy "Szia!"
7. sor vége a BODYnak
8. sor vége a HTMLnek

Még több HTML (angolul): http://www.w3schools.com/html/

## JavaScript és HTML
Szóval most hogy már tudunk valamit a HTMLről, kössük össze a JavaScripttel!

1. nyiss meg egy új fájlt, írd bele, hogy `console.log("szia konzol");` és mentsd el `program.js` néven
2. az `index.html` fájlt írd át, hogy ez álljon benne - ne másold át, azzal hogy beírod, tanulsz :)
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
	</head>
	<body>
		Szia!
		<script src="program.js"></script>
	</body>
</html>
```
Ez annyival csinál többet, mint az előző alap, hogy betölti a "program.js" fájlt és lefuttatja JavaScriptként.

Frissítsd a böngészőben a weboldalad (F5), és nézd meg a konzolt!

Ennyi. Most már írhatunk a saját gépünkön, még internet sem kell, juhé!

#Interakció a felhasználóval

Az eddigi programjaink kevéssé voltak összetettek, mert nem lehetett beleavatkozni a futásukba. Ennek vége, itt az idő, hogy a felhasználó döntésein is múljon, mi történik.

## 1. Feladat: még egyszer: egy kör kerülete és területe - másképp
Az előző órán megoldottad már ezt a feladatot, de most a felhasználótól fogjuk bekérni a kör méretét. Így már egy hasznos weboldalunk lesz, amin ki tudjuk számítani egy kör kerületét és területét.

Segítségnek, megírtam az alapokat.

Az index.html alap:
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
	</head>
	<body>
		<p>Írd be a kör sugarát: <input type="number" id="sugar"></p>
		
		<button onclick="szamolj()">Mehet</button>
		
		<p id="kijelzo"></p>
		
		<script src="./program.js"></script>
	</body>
</html>
```

A program.js alap:
```js
function szamolj() {
	var sugarElem = document.getElementById('sugar');
	var r = parseInt(sugarElem.value);

	// Ide írd a megoldásodat:

}
```

Amikor a gombra kattint a felhasználó, a "szamolj" nevű függvény meghívódik. Ennek az elején a bemeneti mezőben lévő szám (input) beolvasódik a `sugarElem` változóba, majd, mivel az érték (value) egy string, szöveggé alakul, és már meg is van a felhasználó által megadott sugár érték :)