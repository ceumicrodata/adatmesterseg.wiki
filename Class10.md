Az [órán bemutatott kód](http://nbviewer.ipython.org/gist/korenmiklos/a86ed47e366774da484b).

# A táblázat mint adatstruktúra

http://en.wikipedia.org/wiki/Table_%28database%29

- `table`, `spreadsheet`, ~~`database`~~
- `row`, `record`, `observation`
- `field`, `variable`, `column'

Minden sorban ugyanazok a változók (pl. tranzakciós adatok, kérdőív rögzítésekor), ugyanazzal a jelentéssel. De: a séma gyakran változik. Sok hiányzó adat.

A sorok egymásutánisága mindegy.

Statisztikai elemzéshez a leggyakrabban használt adatstruktúra.
```mathjax
\hat \beta = (X'X)^{-1}X'Y
```

Gyakran használt műveletek:
- sorok kiválasztása (`filter`, `where`, `if`)
- oszlopok kiválasztása (`select`, `drop`, `keep`)
- soronkénti műveletek (`gen`)
- aggregálás (`sum`)
- csoportosítás (`collapse`)
- más táblákkal kapcsolás (`join`, `merge`, `append`)

# A táblázat mint user interface

Jó példa: https://docs.google.com/spreadsheets/d/1Vdxi6a-hjxAzR0moSVm-J9iGOxqScdJLJ-4z06mYFhY/edit?usp=sharing

Közepesen jó példa: https://docs.google.com/spreadsheets/d/1Wf_dAUKg7jjwExax52gs4du4VrylC8IrHVHUSxi5Alg/edit?usp=sharing

Rossz példa: https://docs.google.com/spreadsheets/d/1foJGF3AN1cXFypDFvF8bw-he3CA58SrHxWLrrc4sLao/edit#gid=1628735817

# A táblázat mint adattárolási mód

- `xls`: Ha lehet, ne.
- `csv`: Könnyű, bármivel olvasható, de nem szabvány - félre lehet értelmezni. A séma (melyik változó mit jelent, és milyen értekeket vehet fel), elveszik.
- `dta`: Benne van a séma is, de csak a Stata tudja olvasni.
- nagy adattáblák (pl. HDF)
- relációs adatbázisok

https://gist.github.com/korenmiklos/ce005ca8bf34363dbb0d