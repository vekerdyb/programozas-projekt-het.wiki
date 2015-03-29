#Interakció a felhasználóval
Az eddigi programjaink kevéssé voltak összetettek, mert nem lehetett beleavatkozni a futásukba. Itt az idő, hogy a felhasználó döntésein is múljon, mi történik.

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