A házifeladatot `VezeteknevKeresztnev.py` nevű file-ként kérjük emailben a következő óra előtti nap végéig.

A file tartalmazza a `new_matrix()` fv-t és a megoldásokat az alábbi feladatokhoz:

1. készíts a `new_matrix()` függvénnyel egy 3x4-es mátrixot egy `matrix` változóba, és módosítd úgy, hogy ez legyen belőle:

   ```python
   print matrix
   [[0, 0, 0, 0], [0, 0, 1, 0], [0, 1, 2, 3]]
   ```

   segítség: ugyanúgy, ahogy az [órán](https://github.com/ceumicrodata/adatmesterseg/blob/master/code/class4.py#L108) a második sorbeli egyes belekerült.

2. `print_matrix(matrix)`

   - írj egy olyan függvényt, ami kiír egy tetszőleges dimenziójú mátrixot ismerős formában: számok soronként, oszloponként, a számok egyjegyűek, nem negatívok (vagyis pont 1 karakter helyet foglalnak el).
   - hívd is meg ezt a függvényt az első feladatbeli változóra
   
   pl. ilyen legyen a kiírás:

        0000
        0010
        0123

   vagy szóközzel elválasztva:

        0 0 0 0
        0 0 1 0
        0 1 2 3

   segítség: kiindulásnak jó, ha ez van (`print row_as_list`):

        [0, 0, 0, 0]
        [0, 0, 1, 0]
        [0, 1, 2, 3]

   de innen tovább kell dolgozni, hogy a fentiek valamelyike legyen - `[` `,` `]` karakterek nélkül!
   (nézd meg a [`print_matrix` fv-eket](https://github.com/ceumicrodata/adatmesterseg/blob/master/code/class4.py#L113), de valami ciklus kell majd egy tetszőleges méretű mátrix kiírásához)

3. `reversed(string)` (ismét)

    Írj egy olyan függvényt, ami az input stringet fordítva adja vissza.

    ```python
    assert reversed('asd') == 'dsa'
    ```

    majdnem mindent használhatsz, amit eddig tanultunk

    De:
    - ne használd a `str[::-1]` operátort, ill. a `list.reverse()` metódust vagy a `reversed(..)` függvényt!
    - (csak ha a múlt órára volt már érvényes megoldásod) találj egy olyan megoldást, amiben csak class3-beli konstrukciók vannak (string műveletek, rekurzió), vagyis nincs `list`, `for`, `while`
