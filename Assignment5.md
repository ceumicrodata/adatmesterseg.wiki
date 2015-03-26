Ha egy szgveebön az eslő és uolstó btűet a hlyéen hujgyak, jól oaavstlhó mraad, brámi is tjéöntern a tbböi bűtveel. 

Ez az úgynevezett [typoglicemia](http://en.wikipedia.org/wiki/Typoglycemia).

Írj Python-programot, ami a sztenderd inputról beolvas egy magyar nyelvű szöveget, a szavak első és utolsó betűjét a helyükön hagyja, a többit pedig véletlenszerűen fölcseréli. Az eredményt a sztenderd outputra írd ki. 

Mivel magyar nyelvű szöveget vársz, figyelj arra, hogy a [többjegyű mássalhangzók](http://helyesiras.mta.hu/helyesiras/default/akh#cim_fejezet1) (pl. `cs`, `dzs`) egy betűnek számítanak, és együtt kell maradniuk. A hosszú mássalhangzókkal (pl. `nny`) és régies írásmóddal (pl. `weöres`) ne törődj, mint ahogy azzal se, hogy lehetnek hamis kétjegyű betűk (pl. az `edzés`-ben lévő `dz`-t tekintsd `dz`-nek)! Az ékezetes betűk miatt UTF-8 kódolásban van az input, és abban legyen az output is!

A beolvasás és kiírás közti transzformációt a `typoglicemia()` függvény hajtsa végre (természetesen használhatsz további föggvényeket és osztályokat is). Ennek a működését a `test.py` programmal tudod tesztelni. Ha lefuttatod a tesztprogramot `python test.py`, az alábbi üzenetet kell kapjad:

	.................
	----------------------------------------------------------------------
	Ran 17 tests in 0.003s

	OK


A tesztelés arra is jó, hogy lásd, milyen feature hiányzik még a programból. Ha minden teszt jól lefut, kész vagy.

A test.py-t innen tudod letölteni: https://raw.githubusercontent.com/ceumicrodata/adatmesterseg/master/assignment/5/test.py

A megoldásokat továbbra is `VezetéknévKeresztnév.py` formában várjuk!  (ebben az esetben az elkészült `typoglicemia.py`-t átnevezve kell elküldenetek)

Megoldás
========
https://gist.github.com/krisztianfekete//458e486d5d937246906e#file-typoglicemia-py