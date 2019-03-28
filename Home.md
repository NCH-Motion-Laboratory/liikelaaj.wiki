# Liikelaajuus-ohjelma

## Yleistä
Ohjelmaa käytetään liikelaajuus- ja voimamittausten syöttämiseen ja raporttien tekoon.

## Ohjelman käyttö
Syötekenttien välillä voi liikkua hiirellä tai tab-näppäimellä. 'NR' -valinta joissain syötteissä tarkoittaa 'Normaalin rajoissa'. Esc-näppäimellä voi palauttaa numeeriset kentät oletusarvoon (ei mitattu)

Ohjelma tallentaa jatkuvasti syötettyjä tietoja varmennustiedostoon /Temp -hakemiston alle. Jos ohjelma kaatuu odottamatta, seuraavalla käynnistyksellä sen pitäisi löytää ja palauttaa varmennustiedosto. Data kannattaa säännöllisesti myös tallentaa tiedostoon.

## Dataformaatti
Ohjelma tallentaa mittausdatan tekstimuotoisessa JSON-formaatissa (JavaScript Object Notation). Näitä tiedostoja voi lukea myös tekstieditorilla (esim. Wordpad). JSON-muodossa tallennettuja tiedostoja voi ladata takaisin ohjelmaan.

Huom! Ohjelma tuottaa UTF-8 -koodattuja JSON-tiedostoja, joten jos tiedostoja muokataan tekstieditorilla, sen pitää osata käsitellä UTF-8:aa asianmukaisesti (esim. Notepad ei välttämättä osaa).

## Raporttien teko
Syötetyn mittausdatan perusteella voi tehdä tekstimuotoisia tai Excel-raportteja. Raportit käyttävät raporttipohjia, jotka ovat ohjelman omassa hakemistossa (ks. kohta 'muokkaus' alla).
Raportteja ei voi ladata takaisin ohjelmaan. Jos haluat tehdä uuden raportin, lataa ensin mittausdata JSON-tiedostosta ja valitse sitten 'Tee raportti'.

