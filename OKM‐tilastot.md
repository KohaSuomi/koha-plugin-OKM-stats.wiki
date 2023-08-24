(kesken)
# Biblio_data_elements-taulun rakenne

+------------------+-------------+------+-----+---------------------+-------------------------------+
| Field            | Type        | Null | Key | Default             | Extra                         |
+------------------+-------------+------+-----+---------------------+-------------------------------+
| id               | int(12)     | NO   | PRI | NULL                | auto_increment                |
| biblionumber     | int(11)     | NO   | UNI | NULL                |                               |
| biblioitemnumber | int(11)     | YES  |     | NULL                |                               |
| last_mod_time    | timestamp   | NO   | MUL | current_timestamp() | on update current_timestamp() |
| deleted          | tinyint(1)  | YES  |     | NULL                |                               |
| deleted_on       | timestamp   | YES  |     | NULL                |                               |
| primary_language | varchar(3)  | YES  |     | NULL                |                               |
| languages        | varchar(40) | YES  |     | NULL                |                               |
| fiction          | tinyint(1)  | YES  |     | NULL                |                               |
| cn_class         | varchar(10) | YES  |     | NULL                |                               |
| musical          | tinyint(1)  | YES  |     | NULL                |                               |
| celia            | tinyint(1)  | YES  |     | NULL                |                               |
| publication_year | varchar(10) | YES  |     | NULL                |                               |
| itemtype         | varchar(10) | YES  |     | NULL                |                               |
| host_record      | int(11)     | YES  |     | NULL                |                               |
+------------------+-------------+------+-----+---------------------+-------------------------------+

* id
  * rivin id
* biblionumber
  * tietueen biblionumber
  * käytettävä raporteissa JOIN-liitoksissa
* biblioitemnumber
  * tietueen biblionumber
* last_mod_time
  * milloin riviä on viimeksi muokattu
* deleted
  * onko tietue poistettu (0 jos ei, 1 jos on)
* deleted_on
  * milloin tietue on poistettu (ei toimi tällä hetkellä, korjattava)
* primary_language
  * tietueen kieli
  * arvo asetetaan seuraavasti
    * jos tietueen 008-kentästä löytyy kielikoodi, käytetään ensisijaisesti tätä tietoa
    * muutoin käytetään 041$a-kenttää, jos tätäkään ei löydy, käytetään 041$d-kenttää
    * jos kielikoodia ei löydy, käytetään arvona "OTH"
* languages
    * kaikki 041-kentästä löytyvät arvot
    * kielikoodin edessä on tieto siitä, mistä alakentästä arvo on poimittu
* fiction
  * onko tietue kauno- vai tietoaineistoa
  * perustuu kentän 084$a-kenttään
  * **HUOM!** Kenttää _ei_ käytetä tilastoinnissa! 
* cn_class
  * perustuu tietueen 084$a-kenttään
  * kentän arvon tulee olla välillä 80-85
* musical
  * perustuu tietueen 084$a-kenttään
  * kentän arvon tulee olla 78
* celia
  * perustuu tietueen 599$a-kenttään
  * kentän arvona tulee olla "Daisy"
* publication_year
  * tietueen julkaisuvuosi 
  * perustuu tietueen 008-kenttään
* itemtype
  * tietueen aineistolaji
  * perustuu tietueen 942$c-kenttään
* host_record
  * jos tietue on osakohde, sarakkeeseen merkitään emon biblionumber


# Muuta huomioitavaa

* Kauno/tieto jaottelu
  * Perustuu kaikissa tilastoissa **niteen** luokkaan. 

* Lainaajien määrän heitto vuositilaston ja OKM-tilaston välillä
  * Lainaajat lasketaan aina uniikkeina arvoina. Tällöin, jos asiakas on lainannut vuoden aikana useammasta kirjastosta, tämä lasketaan näiden kirjastojen lainatilastoihin. Mutta koska OKM-tilastoissa kirjastot lasketaan ryhmittäin, lainaaja ei esiinny tilastoissa kuin kerran jos kirjastot kuuluvat samaan OKM-ryhmään. 
  * Esim. Tiina on lainannut vuoden aikana kirjastoista A ja B. Vuositilastoissa tämä näkyy niin, että Tiina on uniikki lainaaja sekä kirjastossa A että B. A ja B kuuluvat kuitenki samaan OKM-ryhmään C. OKM-tilastoissa Tiina näkyykin vain kerran uniikkina lainaajana ryhmässä C.  