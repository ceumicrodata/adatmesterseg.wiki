A hacker életérzés
------------------
- http://blog.newrelic.com/2012/09/17/why-nerds-are-cool/

![](http://i.imgur.com/Q8kV8.png)

Az adatmesterség
----------------
[Hal Varian](http://freakonomics.com/2008/02/25/hal-varian-answers-your-questions/?_r=0#more-2345):
>  If you are looking for a career where your services will be in high demand, you should find something where you provide a scarce, complementary service to something that is getting ubiquitous and cheap. So what’s getting ubiquitous and cheap? Data. And what is complementary to data? Analysis. So my recommendation is to take lots of courses about how to manipulate and analyze data: databases, machine learning, econometrics, statistics, visualization, and so on.

- Data science vs data carpentry
- http://db.cs.berkeley.edu/papers/vast12-interview.pdf
- http://db.cs.berkeley.edu/jmh/talks/MADSkills-vldb09.pdf

Miért Python?
-------------
### General purpose programming language
### Human readable keywords and syntax
````python
if bkv not in firms:
    firms.append(bkv)
````
### No boilerplate
````C
int main()
	{
     		int i;
     		for (i = 0; i < 10; i++)
     		{
          		printf ("Hello\n");
         		printf ("World\n");
     		}
     	return 0;
	}
````
versus
````python
def main():
    for i in range(10):
        print 'Hello\n'
        print 'World\n'
    return 0
````
### Flexible use of variables
````python
list = [4,'text',matrix([0,1])]
for item in list:
    print item*2
````
results in 
````python
8
texttext
[[0 2]]
````
### Everything is an object
````python
"FILENAME".lower()
````
rather than
````python
lower("FILENAME")
````

Használt eszközök
-----------------
- **Python (Miniconda disztribúció)**: a lenti linket követve egyszerűen telepíthető bármilyen operációs rendszerre. Windows rendszerre installálva érdemes a telepítéskor feljövő "Advanced Options" ablakban kiikszelni a második lehetőséget ("Register Anaconda as my default Python 2.7"), mert összeakadásokat eredményezhet.
- **parancsor** (Windowsban a PowerShell nevű eszközzel helyettesíthető, a Start menübe begépelve előjövő `powershell.exe`-re kell kattintani).

Néhány egyszerűbb parancs
--------------------------
- `cd`: "change directory", navigálás a fájrendszerben. Pl. `cd c:/Windows` a C meghajtón található Windows mappába visz minket. Fontos, hogy bár alap beállításként a Windows a "\" jelet használja az elérési utakban (pl. `tanulas\rajk\adatmesterseg`), megérti a "/" jelet is ugyanerre a célra. A Unix rendszerek (Mac, Linux) viszont csak az utóbbit értik meg. Ezért érdemes mindig a "/" jelet használni: `tanulas/rajk/adatmesterseg`.
- `cd ..`: a jelenlegi könyvtárból egy szintet fejjebb lép (relatív hivatkozás). Több szintet is lehet egyszerre, pl. `cd ../..`)
- `pwd`: "print working directory", kiírja a könyvtárt, ahol jelenleg vagyunk. A parancssorból amúgy is látszik, de bizonyos programokon belül hasznos lehet.
- `mkdir`: "make directory", létrehoz egy alkönyvtárat a jelenlegin belül, pl. `mkdir adatmesterseg` létrehozza az "adatmesterseg" nevű mappát a jelenlegin belül.
- `ls`: kilistázza az adott mappában található fájlokat, almappákat, stb.
- `python`: Ha a python már telepítve van, elindítja a parancssoron belül.
- `conda install`: Különböző python csomagok telepítése a Miniconda segítségével. Pl. `conda install ipython` telepíti az `ipython` csomagot (a kérdésre "y"=yes válaszolással)

Linkek
------
- [Python miniconda, 2.7](http://conda.pydata.org/miniconda.html)