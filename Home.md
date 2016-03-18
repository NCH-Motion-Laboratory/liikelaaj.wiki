# Liikelaajuus-ohjelma

## Yleistä
Ohjelmaa käytetään liikelaajuus- ja voimamittausten syöttämiseen ja raporttien tekoon.

## Ohjelman käyttö
Syötekenttien välillä liikutaan tab-näppäimellä. 'NR' -valinta joissain syötteissä tarkoittaa 'Normaalin rajoissa'.

## Datan tallentaminen
'Tallenna' -nappi tallentaa mittausdatan JSON-formaatissa (JavaScript Object Notation). Näitä tiedostoja voi lukea myös tekstieditorilla (esim. Notepad), tosin luettavuus ei ole kovin hyvä. JSON-tiedostoja voi myös ladata takaisin ohjelmaan. 

## Raportin teko
'Tee raportti' -napista voi tallentaa tekstimuotoisen raportin. Raportti käyttää raporttipohjaa, joka on ohjelman omassa hakemistossa. Tekstiraportin pohja on text_templates.py.

## Raporttipohjan muokkaus
Raporttipohjassa muuttujien nimet ovat {}-merkkien sisällä, esim. {AntropPituus} on potilaan pituus. Raporttipohja on jaettu #-merkeillä osioihin. Jos osion sisällä on muuttujia, osio tulostetaan vain, mikäli jokin muuttujista on mitattu. 

## Ohjelman asentaminen
Ohjelma on helpointa asentaa käyttäen git-versionhallintajärjestelmää. Kun git on asennettu, ohjelman voi asentaa komennolla:

    git clone https://github.com/jjnurminen/liikelaaj.git

Vaihtoehtoisesti ohjelman voi hakea esim. zip-pakettina osoitteesta: https://github.com/jjnurminen/liikelaaj

## Tekniset vaatimukset
Ohjelma on tehty Python 2.7 -ohjelmointikielellä ja Qt 4.8 -käyttöliittymäkirjastolla. Esim. Anaconda-jakelupaketilla ohjelma toimii suoraan. Ohjelma toimii sekä Windows- että Linux-käyttöjärjestelmissä.







