valasztas.hu parszolásának befejezése

1. Írd ki csv file-ba azt a html-ből utolsó órán kinyert adatot, hogy megye, település és szavazókör-kódonként melyik párt hány szavazatot kapott. A file így nézzen ki:
megye telepules szavazokor part                szavazat
1     1         1          SZOCIÁLDEMOKRATÁK   7
1     1         1          LMP                 77
.
.
.

Segítségképp felhasználható az alábbi kód, amit a megadott helyeken ki kell egészíteni. A unicodecsv modult külön kell installálni.

def create_csv():
    keys = ['megye', 'telepules', 'szavazokor', 'part', 'szavazat']

    writer = unicodecsv.DictWriter(sys.stdout, fieldnames=keys)
    writer.writeheader()
    data = get_all_megye()
    for megye in data.keys():
        for telepules in data[megye].keys():
            ------------------------------------
                results = ------------------------
                for result in results:
                    result['megye'] = megye
                    -------------------------
                    -------------------------
                    writer.writerow(result)
