Ha egy szgveebön az eslő és uolstó btűet a hlyéen hujgyak, jól oaavstlhó mraad, brámi is tjéöntern a tbböi bűtveel. 

Ez az úgynevezett [typoglicemia](http://en.wikipedia.org/wiki/Typoglycemia).

Írj Python-programot, ami a sztenderd inputról beolvas egy magyar nyelvű szöveget, a szavak első és utolsó betűjét a helyükön hagyja, a többit pedig véletlenszerűen fölcseréli. Az eredményt a sztenderd outputra írd ki. 

Mivel magyar nyelvű szöveget vársz, figyelj arra, hogy a [többjegyű mássalhangzók](http://helyesiras.mta.hu/helyesiras/default/akh#cim_fejezet1) (pl. `cs`, `dzs`) egy betűnek számítanak, és együtt kell maradniuk. A hosszú mássalhangzókkal (pl. `nny`) és régies írásmóddal (pl. `weöres`) ne törődj! Az ékezetes betűk miatt UTF-8 kódolásban van az input, és abban legyen az output is!

A beolvasás és kiírás közti transzformációt a `typoglicemia()` függvény hajtsa végre (természetesen használhatsz további föggvényeket és osztályokat is). Ennek a működését a `typoglicemia_test.py` programmal tudod tesztelni. Ha lefuttatod a tesztprogramot, az alábbi üzenetet kell kapjad:

XXX