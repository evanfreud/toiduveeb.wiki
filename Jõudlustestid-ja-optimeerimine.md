Siia lehele on koondatud nii jõudlustestid kui ka optimeerimine. Optimeerimiseelsed ja
optimeerimisjärgsed näitajad on saadud JMeteri abil.

Kuna testi ajal veebilehel ringi liikudes laaditi alla palju faile ning nende nimekiri ei 
mahtunud korraga ekraanile, siis on testid jaotatud eraldi neljaks: <br />
- veebilehtede laadimine ilma muude ressurssideta <br />
- veebilehtede laadimine koos sealsete piltidega <br />
- erinevate kategooriate toodete piltide laadimine pealehel <br />
- javascript ja css failide laadimine <br />

Testi ajal on simuleeritud kasutaja liikumist ja tegevust erinevatel lehekülgedel, registreerimist,
sisselogimist, toodete ostukorvi lisamist, jne..  <br />

Tulemused on toodud paarikaupa: enne ja pärast optimeerimist. Sinisega on värvitud need read, mis
näitavad faile, mille laadimine võttis rohkem aega.<br />

**Veebilehtede laadimine** <br/>
Kõige rohkem võttis aega lehtede "pealeht", "tarne", "meist" ja "registreerimine" laadimine, mida võib ka arvata,
sest pealeht on kõige sisulisem, "meist" lehel on google map ja "tarne" lehel on interaktiivne kaart. <br />
Enne:
![](http://i65.tinypic.com/314scnq.png)

Pärast:
![](http://i65.tinypic.com/28kiut3.png)

**Piltide laadimine** <br/>
Veebilehel ringi liikudes osutub absoluutselt kõige ajakulukamaks toiminguks taustapildi laadimine. <br />
Enne:
![](http://i67.tinypic.com/29xc4ti.png)
Pärast:
![](http://i63.tinypic.com/21jsz8x.png)

**Tootepiltide laadimine** <br/>
Pealehel tooteid sirvides leiduvad mõned teistest piltidest tunduvalt mahukamad tootepildid. <br />
Enne:
![](http://i64.tinypic.com/1fin40.png)
Pärast:
![](http://i63.tinypic.com/izars2.png)

**Javascripti ja CSS laadimine** <br/>
CSS ja Javascript failidest võtab kõige rohkem aega bootstrap ja jquery failide laadimine. <br />
Enne:
![](http://i67.tinypic.com/v66ez7.png)
Pärast:
![](http://i65.tinypic.com/minkvb.png)

**Optimeerimiseelsed laadimisajad olid üldiselt väga pikad, mis võib olla põhjustatud sellest,
et keegi teine tegi samal ajal jõudlusteste.** <br />
Millegipärast tekkis testi ajal kogu aeg HTTP Request error (tabelite ülemine rida), mille käitlemine
võttis testi ajal väga palju aega (20-40 sekundit), mistõttu on antud testis päringule mitte vastamise
ülemiseks ajapiiriks seatud 2 sekundit, peale mida ootamine lõpetatakse. <br />

## Optimeerimine
Google PageSpeed andis optimeerimiseelsele Toiduveebi lehele telefoni- ja arvutikasutuse korral vastavalt 48/100 ja 51/100 
punkti. PageSpeedi soovitused veebilehe optimeerimiseks olid järgnevad:
- pildimahtude vähendamine
- html'i, css'i ja javascripti minimeerimine
- GZIP pakkimine veebiserveris
- javascript'i ja css'i asünkroonimine

Enne:
![](http://i65.tinypic.com/6omqsg.png)

![](http://i67.tinypic.com/wt6s82.png)

Optimeerimisvõtted olid järgnevad:
- pildimahtude vähendamine
- css'i ja javascripti minimeerimine
- GZIP pakkimine veebiserveris

Pildimahtude vähendamine oli kõige olulisem, kuna suurem osa laadimisajast kulus piltidele.
Html'faile ei minimeerinud, kuna see on riskantsem ning võib veebilehte rikkuda. <br />
GZIP pakkimine toimus cPanel'is veebilehe optimeerimise menüüs.
Asünkroonimist ei võtnud kasutusele, kuna millepärast veebileht ei laadinud asünkroonitud javascript faile,
mistõttu jäi suurem osa funktsionaalsusest veebilehel puudu. <br />

Andmed jõudluse paranemisest on toodud üleval olevates tabelites "Pärast:" ning all on toodud
Google PageSpeedi tulemus pärast veebilehe optimeerimist. <br />

![](http://i68.tinypic.com/j8eeyh.png)

![](http://i67.tinypic.com/2i1p9ut.png)