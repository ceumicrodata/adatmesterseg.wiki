# Eszközök

## ipython

- élő környezet
- tab-ra nevek kiegészítése
- nevekre dokumentáció (`?`- írva a név végére, ha `??`, akkor a név kódját mutatja), ez egy idő után jobb, gyorsabb, mint a weben keresni


## pythontutor

http://pythontutor.com/visualize.html#mode=edit


# Új típusok

## dict (map, mapping)

key -> value

- kulcsoknak immutable-nak kell lenniük (`tuple` működik, `list` nem)
- az értékekre nincs megkötés

- létrehozás:
    - üres dict: `{}`
    - `{'a': 1, 1: 'a'}`
    - `dict(a=2, b=4)`
    - ```python
        dict(
            (
            (1, 2),
            (3, 4),
            (5, 6)
            )
        )
        ```
- kulcshoz tartozó érték - sima indexelés:
    `d[key]`
- kulcshoz érték rendelés:
    `d[key] = value`
- kulcs törlése:
    `del d[key]`
- létezik-e a kulcs?
    `key in d`
- default, ha a kulcshoz nincs érték:
    `d.get(key, default_if_key_unknown)`
- összes kulcs:
    `d.keys()`
- ciklus kulcsokon:
    ```python
    for key in d:
        d[key]
    # keys are NOT ordered:
    for key in dict(a=1, b=2, c=3, d=4):
        print key
    ```


## set

Az értékeknek immutable-nek kell lennie!

műveletek:
```python
.add
.union
.difference
.intersection
```

különbség `dict` és `set` közt?


# Rendezés

- helyben
    `list.sort()`
- új listát készítve, függvényként
    `sorted(iterable)`


# File IO

## reading

```python
f.read()
f.readlines()
for line in f:
    ...
```


## writing

```python
f.write(what)
f.flush()
```


## Név nélküli, előre definiált file-k

```python
sys.stdin
sys.stdout
sys.stderr
```


## FileSystem

```python
import os
os.listdir(dir)      # -> filenames

open(filename, mode) # -> file
file.read()          # -> text
file.readlines()     # -> [lines]
file.write(what)
file.close()

file.close()

with open() as f:
    f.read()

with open() as f:
    f.write()

# file törlése
os.remove(filename)
# egész directory törlése tartalommal együtt
shutil.rmtree(directory)
```

## Honnan szerzünk file neveket?

scripteknél: a kódba beleégetjük

tool-oknál:
- command line paraméterből
    `sys.argv`, ill. több tanulással az `argparse` modul
- egy ismert nevű config file-ból


# [Házi feladat](Assignment6)
