# Előző órai typoglycemia

Az előző órai feladat beadási idejét kérésetekre egy héttel meghosszabbítottuk.


# File, string műveletek

## Feladatok

Írj függvényeket a lenti feladatok megoldására, úgy, hogy
- a függvények paramétere a file neve legyen (ill. más paraméter is, ha a feladat kívánja - pl. `n`, output file neve)
- mindkét csoportból csinálj meg feladatokat: többet tanulsz, ha a mindkét csoportból megcsinálsz kettőt, mintha az elsőből az összeset.

**A feladatok nehézség szerint vannak rendezve, nem kell az összeset megcsinálni**.

A beadandó file a szokásos `VezetéknévKeresztnév.py` alakú legyen.


### Karakterek, szavak

A megoldáshoz készült fv-ek neve `solution_a_` + feladat sorszáma legyen, pl. `solution_a_1`, de a fv-ekhez megjegyzésként (comment) írjátok oda, hogy milyen nevet adnátok a függvénynek.

1. Hány karakterből áll a file?
1. Hány szóból áll a file?
1. Hány különböző szóból áll a file?
1. Milyen hosszú a leghosszabb szó?
1. Mi a leghosszabb szó?  (szavak?)
1. Mik az n. leghosszabb szavak és milyen hosszúak?
1. Mi a leggyakoribb szó, és hányszor fordul elő?
1. Mi az n. leggyakoribb szó, és hányszor fordul elő?


### Nagyobb egységek

A megoldáshoz készült fv-ek neve `solution_b_` + feladat sorszáma legyen, pl. `solution_b_1`, de a fv-ekhez megjegyzésként (comment) írjátok oda, hogy milyen nevet adnátok a függvénynek.

1. Mik a szövegrészcímek?  (section-titles, a weboldalon ezek **bold**-ok)
1. Írd ki a file-t egy új file-ba úgy, hogy a szövegrészcímek előtt 2 üres sor van, az egyes bekezdések előtt pedig 1 üres sor van
1. Írd ki a file-t több file-ba úgy, hogy minden szövegrész saját file-ba kerüljön, a file-ok neve pedig ilyen legyen: *{two-digit-section-number}-{section-name-with-words-separated-by-dashes}.txt* pl. az első részből készült file neve: *01-Private-Cities-101.txt*
1. Készíts egy új file-t, amiben egy sor egy mondat, de vigyázz:
    - van kérdő mondat is, nem csak kijelentő
    - idézőjelben is van teljes mondat, amit nem akarunk külön sorba írni (ez egy mondat része csak)


## Adat a feladatokhoz

https://github.com/ceumicrodata/adatmesterseg/blob/master/data/private-cities.txt
Ez [innen](http://fee.org/freeman/detail/private-cities-101) lett kimásolva, a formázás elveszett a másolás közben.

A szöveg az ismereteinket, nézeteinket nem feltétlenül tükrözi, adatnak használjuk.

Megoldás
========
http://nbviewer.ipython.org/gist/krisztianfekete/458e486d5d937246906e/class6.ipynb