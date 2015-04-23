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

# A táblázat mint user interface

# A táblázat mint adattárolási mód

- `xls`: Ha lehet, ne.
- `csv`: Könnyű, bármivel olvasható, de nem szabvány - félre lehet értelmezni. A séma (melyik változó mit jelent, és milyen értekeket vehet fel), elveszik.
- `dta`: Benne van a séma is, de csak a Stata tudja olvasni.
- nagy adattáblák (pl. HDF)
- relációs adatbázisok
