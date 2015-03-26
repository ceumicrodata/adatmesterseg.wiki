Web scraping
============
Próbáljunk meg információt kinyerni a [Közbeszerzési Értesítőből](http://ceumicrodata.github.io/regi.kozbeszerzes.hu/static/KEarchiv/index.html)!

1. Felderítés
-------------
- Milyen adatok vannak az oldalon?
- Hogyan érem el az oldalakat? (Lásd http request/response később.)
- Van-e valami egyértelmű mintája az URL-eknek?
- Szabad-e robotot használnom? `robots.txt`
- Van-e valamelyien "védelem" az oldalon? (Session, cookie, jelszó, javascript, captcha.)

2. Letöltés
-----------
- [Hogy működik a web?](http://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)
- [`requests`, egy Python library](http://docs.python-requests.org/en/latest/user/quickstart/)
- Megoldási módok:
  - brute force: Végigsétálunk a letöltendő oldalak listáján, és mindet letöltjük.
  - crawl: Egy pontból kiindulva a nekünk kellő linkeket végigkövetjük. 
  - search: Az oldal keresőjére támaszkodva "crawl"-olunk.

3. Adatkinyerés
---------------
4. Adatmentés
-------------

Működő scraper példák
=====================

- https://morph.io/korenmiklos/hu_domains
- http://kozbeszerzes.ceu.hu/howtouse.xhtml
- https://github.com/ceumicrodata/valasztas-terkep