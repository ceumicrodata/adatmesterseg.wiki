Három részből áll a házi feladat: három függvényt kell írni

1. `is_divisible(number, divisor)`

	Írj egy olyan függvényt, ami eldönti, hogy egy egész szám osztható-e egy másikkal maradék nélkül.

	```python
	assert is_divisible(8, 2)
	assert not is_divisible(8, 3)
	assert not is_divisible(1, 2)
	```

	A megoldáshoz segítség, ami az órán nem hangzott el:

	`int(x)` = x egész része
	`int(1.9) == 1`

	Ha a `from __future__ import division`-nal kezdődik a file, akkor

	```python
	3 / 2 == 1.5
	3 // 2 == 1  # egész osztás
	```

2. `limited_name(name)`

	Írj egy olyan függvényt, ami a hossztól függően más nevet ad vissza: az input név egy string, ami `'vezetéknév keresztnév'` alakú, ha a név hosszabb, mint 19, akkor csak a keresztnév az eredmény, különben a teljes név.

	```python
	assert limited_name('x y') == 'x y'
	assert limited_name('xxxxxxxxxxxxxxxx yyy') == 'yyy'
	```

3.  `reversed(string)`

	Írj egy olyan függvényt, ami az input stringet fordítva adja vissza.

	```python
	assert reversed('asd') == 'dsa'
	```