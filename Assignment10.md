***
### CSV írás

Vedd a valasztas.hu oldalról lescrapelt és parszolt eredményeket. Ennek ugye valamilyen ilyen formában kell lennie:

        megye   telepules   szavazokor  part                szavazat
        1       1           1           SZOCIÁLDEMOKRATÁK       3
        1       1           1           LMP                     123
        ...     ...         ...         ...                     ...

(Nem baj, ha nincs meg a teljes adat, használhatod a feltöltött [mintát](https://github.com/ceumicrodata/adatmesterseg/blob/master/data/ass9-sample.csv) is.

Írd ki minden párt eredményét külön-külön csv-be! Tehát pl az `lmp.csv` nagyjából így nézne ki:


        megye   telepules   szavazokor  szavazat
        1       1           1               3
        1       1           2               98
        ...     ...         ...             ...
