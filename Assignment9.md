
***
### Valasztas.hu parszolásának befejezése

Szükséged lesz az eddig megírt build_url, get_page, get_all_szavazokor, get_all_telepules, get_all_megye, get_parteredmenyek függvényekre.

**1** Írd ki csv file-ba azt a html-ből utolsó órán kinyert adatot, hogy megye, település és szavazókör-kódonként melyik párt hány szavazatot kapott. A csv-nek ilyen szerkezete legyen:

        megye   telepules   szavazokor  part                szavazat
        1       1           1           SZOCIÁLDEMOKRATÁK       3
        1       1           1           LMP                     123


Segítségképp felhasználható az alábbi kód, amit a megadott helyeken ki kell egészíteni. A unicodecsv modult külön kell installálni.


    def create_csv():
        # ezek lesznek a csv oszlopnevei
        keys = ['megye', 'telepules', 'szavazokor', 'part', 'szavazat']

        writer = unicodecsv.DictWriter(open('part_szavazat.csv', 'a'), fieldnames=keys)

        # kiírja a csv fejlécét, az oszlopneveket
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

**2** Módosítsd a megyéket, településeket és szavazóköröket lekérő függvényeket úgy, hogy mind a 20 megyekódon és az összes település,- és szavazókör-kódon végigmenjen. 
Példa:  

    def get_all_szavazokor(megye, telepules):
        data = {}
        szavazokor = 1
        while True:
            document = get_page(megye, telepules, szavazokor)
            if not document:
                break
            data[szavazokor] = document
            szavazokor += 1
        return data

**3** Írd ki az összes eredményt egy csv-be. (El fog tartani egy darabig, amíg leszedi az oldalakat.)

### Linkek megkeresése egy oldalon

**4** A http://index.hu/24ora keresőjében keress rá a 'snowden' kifejezésre, és scrapeld le az eredményt. Ebből a html-ből gyűjtsd ki azokat a linkeket, amik egy találati cikkre mutatnak. (Link: 'a' tag. A BeautifulSoup dokumentáció (http://www.crummy.com/software/BeautifulSoup/bs4/doc/) elején találsz egy konkrét példát arra, hogyan lehet ezekből megkapni az URL-t, vagyis  a 'href' tulajdonságot.) (Hint: a keresési találatok több módon is megkülönböztethetőek az oldal többi elemétől, például az őket tartalmazó elem id-ja 'talalatok', és mindegyik 'article'.) 

**5** Menj végig az összes találati linken, és töltsd le az egyes cikkek html-jét. 

**+1** A html-ből nyerd ki a cikk szövegét.