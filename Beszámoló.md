A beszámoló egy rövid adatalapú projekt ("adattermék") elkészítése. A projekt három munkafázisa:

1. Adatok letöltése (tipikusan webről, pl. valasztas.hu, kozbeszerzes.ceu.hu)
2. Adatok manipulálása (pl. HTML parszolása, átalakítás spreadsheetté)
3. Egyszerű statisztika prezentálása és értelmezése (pl. a Jobbikra adott szavazatok megoszlása az egyes megyékben)

Beadandó a teljes Python-kód és egy 1-3 oldalas PDF fájl néhány táblázattal és ábrával, valamint néhány bekezdés szöveggel. A szöveg írja le pontosan az adatforrást és a módszertant, mutassa be az ábrákat, és adjon rájuk egy vagy több lehetséges értelmezést.

## Mintaprojekt

1. Letöltöm az USD árfolyamadatokat a valutacentrum.hu-ról egy adott napra, az összes város összes pénzváltójára.
2. Átalakítom az adatokat oly módon, hogy az egyes települések, Budapesten belül a kerületek, valamint a pénzváltók is megkülönböztethetők. Pl. változók: `telepules`, `penzvalto`, `veteli_arfolyam`, `eladasi_arfolyam`. A két árfolyamból számolok egy árfolyamrést.
3. Hisztogramot készítek, ami bemutatja az árfolyamrés eloszlását. Oszlopdiagramon ábrázolom az árfolyamrést Budapest belső kerületeiben, külső kerületeiben és egyéb településeken.
4. Leírom a pontos adatforrást (URL, melyik napra szűrtem), a módszertant (Melyik a belső kerület? Milyen statisztikákat számolok?) Bemutatom az ábrákat, hogy mi látható rajtuk, és leírom, hogy a belső kerületekben magasabb az árrés, például mert a turisták kevésbé árérzékenyek.