Az órán bemutatott [kód](https://github.com/ceumicrodata/adatmesterseg/tree/master/code/class12.py).

# Vizualizáció

Szinte önálló tudományággá nőtte ki magát, most csak nagyon bevezető szinten fogalkozunk vele. Az érdeklődők számára ajánlott olvasmányok:

* [An Economist's Guide for Visualizing Data](https://www.aeaweb.org/articles.php?doi=10.1257/jep.28.1.209)
* [Yau, Nathan: Data Points](http://flowingdata.com/data-points/)
* Blogok, pl. [FlowingData](http://flowingdata.com/), [Information is Beautiful](http://www.informationisbeautiful.net/), [Junk Charts](http://junkcharts.typepad.com/)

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