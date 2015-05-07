Az órán bemutatott [kód](https://github.com/ceumicrodata/adatmesterseg/tree/master/code/class12.py) (néhány olyan példával kiegészítve, amelyekre a kedves hölgy miatt már nem jutott idő).

# Vizualizáció

Szinte önálló tudományággá nőtte ki magát, most csak nagyon bevezető szinten fogalkozunk vele. Az érdeklődők számára ajánlott olvasmányok:

* [An Economist's Guide for Visualizing Data](https://www.aeaweb.org/articles.php?doi=10.1257/jep.28.1.209)
* [Yau, Nathan: Data Points](http://flowingdata.com/data-points/)
* Blogok, pl. [FlowingData](http://flowingdata.com/), [Information is Beautiful](http://www.informationisbeautiful.net/), [Junk Charts](http://junkcharts.typepad.com/)
* Egy példa [slope chartra](https://github.com/ceumicrodata/adatmesterseg/blob/master/exhibits/figure2-combined.pdf)

## Python

Számtalan python csomag létezik vizualizációs célra, s azok is folyamatosan fejlődnek. Mi csak a legelterjedtebbel foglalkozunk, ami a [matplotlib](http://matplotlib.org/index.html). A `matplotlib` csomagnak is csak egy részét, a `pyplot`-ot használjuk majd, amelynek szintaktikája nagyon hasonlít a MATLAB-éhoz.


```python
    import matplotlib.pyplot as plt
```

### Egyszerű példa

```python
    plt.plot([1, 2, 3, 5], label='my line')
    plt.ylabel('some random numbers')
    plt.title('My first python graph')
    plt.grid(True)
    plt.legend(loc='upper left')
    plt.show()
```

A python automatikusan hozzáadja az x tengelyt, aminek a default értéke `range(len(y))`, tehát a példában `[0, 1, 2, 3]`.


### Használat a gyakorlatban I: függvény-ábrázolás

Tegyük fel, hogy szeretnénk egy bonyolultabb függvényt ábrázolni, de lusták vagyunk kiszámolni az első és második deriváltakat. Mondjuk legyen a függvény a következő:

![](http://mathurl.com/nu68qhw.png)

Ennek ábrázolásához először határozzunk meg egy értelmezési tartományt, amelyre a függvényt ábrázolni szeretnénk:

```python
   x = range(-100, 100)
```

Írjuk meg a függvényt:

```python
    def my_complicated_function(x):
        return i**4 - 367*i**3 + 1800*i**2 - 789*i + 654
```

Képezzük a függvényértékeket az értelmezési tartományon. Mivel egy listára van szükségünk, miközben a függvényünk egyes elemeken működik, használjuk a list comprehensiont.

```pyton
    y = [my_complicated_function(i) for i in x]
```

Ezután az ábrázolás már egyszerű (a változatosság kedvéért kék szaggatott vonalat használunk). A kapott grafikont el is menthetjük.

```python
    plt.plot(x, y, 'b--')
    plt.savefig('complicated-function.png')    
    plt.show()
```

### Használat a gyakorlatban II: Adatvizualizálás

Nagyon egyszerű a pandas dataframe-ek adatainak matplotlibbel történő ábrázolása. Vegyük például egy szavazókör eredményeit:

```python
    df = pandas.read_csv('../data/result_part.csv')
    restricted_df = df[df.megye == 1][df.telepules == 1][df.szavazokor == 1]
    restricted_df.plot()
    plt.show()
```

Vagy kicsit jobban kontrollálva az outputot:

```python
    restricted_df.plot(kind='bar', x='part', y='szavazat', legend=False)
    plt.show()
```

További referencia például [itt](http://pandas.pydata.org/pandas-docs/stable/visualization.html).