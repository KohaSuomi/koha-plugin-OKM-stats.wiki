## Tilastotarpeet

Syksyllä 2021 kokoontui kolme kertaa tilastoryhmä, joka keräsi yhteen kuntien ja kirjastojen tilastotarpeet ja loi niiden perusteella tarvelistan. Tilastoryhmään kuului: Anni Salonen, Tuomas Kunttu, Jarmo Tikka, Piia Semenoff, Pasi Rantanen, Päivi Knuutinen, Pirjo Sapman, Helmi Boren, Aki Pyykkö, Reetta Pihlaja, Ari Mäkiranta, Anneli Österman, Lari Strand, Emmi Takkinen

### Kuntien tarve

Toimipistekohtaisia tietoja / kuntataso (kirjastoryhmän mukaan). 
* lainat (havaintokirjaston mukaan, holdingbranch)
  * lapset/aikuiset – hyllypaikan mukaan
  * kauno/tieto
  * suomi/ruotsi/muut/saame
  * aineistotyyppi

* hankinnat (kotikirjaston mukaan)
  * lapset/aikuiset – hyllypaikan mukaan
  * kauno/tieto
  * suomi/ruotsi/muut/saame
  * e-aineisto (ei Koha)
  * aineistotyyppi

* kokoelmat (sijainti- ja kotikirjasto, käyttäjän valittavissa, kumman mukaan)
  * lapset/aikuiset – hyllypaikan mukaan
  * kauno/tieto
  * suomi/ruotsi/muut/saame
  * e-aineisto (ei saa Kohasta)
  * aineistotyyppi

* asiakkaat (tiketti #5581: Kuntien tilastotarpeet asiakkaisiin liittyen, ikä- ja aluetilastot)
  * ikä
    * numeerinen arvo syntymäajan pohjalta laskettuna
    * tilastolliset ikäryhmät, esim. 0-5 -vuotiaat. 6-11 -vuotiaat jne.
  * alue – postinumero
    * kuinka paljon postinumeroalueella lainataan
    * missä toimipisteissä lainataan tietyltä postinumeroalueelta
    * kuinka monta aktiivista lainaajaa postinumeroalueella, tarvittaessa aikarajaus, koska lainannut
    * miltä postinumeroalueilta lainataan tietyssä toimipisteessä

* Tehdään tiettyinä ajankohtina ajettava könttä, jonka käyttäjä voi katsoa ruudulta ja halutessaan ladata itselle jatkokäsittelyyn esim. exceliin tai PowerBihin.
  * kuukausittain, kolmannesvuosittain, neljännesvuosittain
  * plugin?

### Kirjastojen tarve

Toimipisteittäin

(Keskeneräinen) Samat kuin yllä, mutta lisäksi:
* lainausten seuraaminen tunneittain toimipisteessä tietyllä aikavälillä, valittavana mitä viikonpäiviä raportti koskee
* poistot
  * lapset/aikuiset – hyllypaikan mukaan
  * kauno/tieto
  * suomi/ruotsi/muut
  * aineistotyyppi
  * luokka (niteen cn_sort-kentässä ensimmäisenä), katkaisumerkillä?
  * hyllypaikka
  * kokoelma
  * hyllytarkenne
  * kieli
    * 008:sta pääkieli, mukaan myös muut, jos mahdollista muihin kieliin
  * poiston aikaleima (niteen timestamp päivittyy, kun se siirretän deleteditems-tauluun)

* kokoelma
  * lapset/aikuiset – hyllypaikan mukaan
  * kauno/tieto
  * suomi/ruotsi/muut
  * aineistotyyppi
  * luokka (niteen cn_sort-kentässä ensimmäisenä), katkaisumerkillä?
  * hyllypaikka
  * kokoelma
  * hyllytarkenne
  * kieli
    * 008:sta pääkieli, mukaan myös muut, jos mahdollista muihin kieliin
  * niteen lainamäärä
  * viimeksi lainattu
  * julkaisuvuosi
  * hankintavuosi
  * lainatuimmat nimekkeet

* lainat
  * ensilainat – uusinnat
  * aineistotyypeittäin
  * lapset/aikuiset 
  * hyllypaikka
  * kokoelma
  * kieli
  * päivä, kellonaika, viikonpäivä
  * automaattilainat (virkailijan asiakastyyppi AUTOM), virkailijalainat (virkailijan asiakastyyppi VIRKAILIJA)



* varausmäärät
  * varatuimmat
    * lapset/aikuiset
    * tieto/kauno
    * aineistotyyppi
    * kieli
  * tehdyt varaukset aikavälillä
  * noudetut varaukset kellonajan mukaan
  * noutamattomien varausten määrä


* hankinnat
  * Hankintatilastot pitää saada niin, että lehdet eivät ole mukana
  * aikaväli pitää pystyä valitsemaan itse
  * hankintakustannusten seuranta, eli mitä on vastaanotettu tietyllä aikavälillä. Euromäärä ja nidemäärä.
    * aineistotyypeittäin 
    * hyllypaikoittain

### Eri kimpoille tehtyjä tilastointiraportteja

* Tiketti #5171: Lappi : raportti hankinnoista kielen mukaan
* Tiketti #5574: OUTI: raporttiin "Kaikkien aikojen lainatuimmat" (452) tarvitaan luokkarajaus ja kirjastorajaus
* Tiketti #5559: OUTI: Palautuksista raportti
* Tiketti #5558: OUTI: lainausraportti, jossa näkyy myös uusintojen määrä
* Tiketti #5514: Turun tilastotarpeita, Nummen kirjasto, 1.1 - 31.5.2022
* Tiketti #5559: OUTI: Palautuksista raportti
* Tiketti #5558: OUTI: lainausraportti, jossa näkyy myös uusintojen määrä
 
---

## Tilastotarpeiden keräys

Tähän wikiin kerätään Tilastotyöryhmän kokoamat tilastotarpeet.

*Raportointityökalua varten kerätyt*

* Vuonna 2016 kerätyt tilastotarpeet, joiden perusteella tehtiin raportointityökalu: attachment:Kohan_tilastotarpeiden_kooste130616.xlsx
* Raportointityökalun dokumentaatio

*Lappi*

Kovasti olivat tyytyväisiä OKM-tilastoihin + siihen mitä jo kaavailtiinkin eli omatoimiajan ja automaattien tilastoista.

*Helle*

Lainojen määrä kuukausittain & vuosittain sekä toimipisteittäin että koko kunta yhdellä kertaa
* Kokonaislainauksen lisäksi:
  * Lainat kielittäin, jaoteltuna aikuisten & lasten ja nuorten aineistoon
  * Lainat aineistolajeittain, jaoteltuna aikuisten & lasten ja nuorten aineistoon
  * Lainat asiakastyypin mukaan
  * Koulukirjastojen lainat erikseen muiden toimipisteiden lainoista

Hankintojen määrä kuukausittain & vuosittain sekä toimipisteittäin että koko kunta yhdellä kertaa
* Kokonaismäärän lisäksi:
  * Hankinnat kielittäin, jaoteltuna aikuisten & lasten ja nuorten aineistoon
  * Hankinnat aineistolajeittain, jaoteltuna aikuisten & lasten ja nuorten aineistoon sekä kielittäin (esim. äänikirjojen kielijakauma)

Hankintatilastot pitää saada niin, että lehdet eivät ole mukana

Huom. hankinnat pitää saada mukaan tilastoihin riippumatta siitä, onko ne vastaanotettu hankintaohjelmaa käyttäen vai ei. Myös niteet, jotka on rekisteröity suoraan tietokantaan luettelointivaiheessa ilman hankintaohjelmaa olisi välttämätöntä saada mukaan.

*OUTI*

* Lainat:
  * Kolmannesvuosittain lainamäärä
  * Lainat asiakastyypin / kirjaston mukaan
  * Aikuisten aineiston lainamäärä ja lasten aineiston lainamäärä
  * Lainaajien kotikunta
  * Kaunokirjallisuuden ensilainamäärä ja tietokirjallisuuden ensilainamäärä

* Varaukset:
  * Vieraskielisen aineiston osalta varatuimmat

* Poistot:
  * Aikuisten poistettu aineisto kieli- / aika- / kirjasto-rajauksella

* Kokoelma
  * Tietokirjallisuuden ja kaunokirjallisuuden määrät kokoelmassa
  * Aineiston ikä: Kokoelmassa pitäisi olla 40 % alle viisi vuotta vanhaa aineistoa. Voikos tätä mitenkään seurata Kohan raporteilla koko Oulun kokoelman tasolla? Lisäksi olisi hyvä pystyä tarkastelemaan toimipistetasolla, hyllypaikkatasolla, tieto/kauno ja vielä luokittain.

* Hankinta
  * Aikuisten aineiston hankintamäärä ja lasten aineiston hankintamäärä

Oulu

* Lainat
  * lainaajien määrä
  * lainoja/asukas
  * aikuisten kirjalainaus
  * lasten- ja nuortenkirjallisuuden lainaus
  * äänitteiden ja kuvatallenteiden lainaus
  * muun aineiston lainaus
* Aineisto
  * kirjoja
  * äänitteitä
  * kuvatallenteita
  * muuta aineistoa



*Vaara*

* Tilastotarpeita OKM-raportin lisäksi:

* toimipistekohtaiset tilastot lainoista, hankinnoista, kokoelmasta, asiakkaista
* luotettava tieto hankinnoista ja kokoelman määrästä kirjastoittain (mm. hankintaportaalin hintavaikutuksen analysointia varten)
* hyllypaikkakohtainen tieto kokoelmista ja hankinnoista aineistoittain 
* luokkakohtaisesti hankintatietoja ja kokoelmatietoja aineistoitttain 
* nidekohtainen lainatilasto kokoelmanhoidon kannalta (paljon/vähän lainatut, lainan hinta/nide ym.)
* lainapiikit nimekkeittäin / niteittäin (onko jollakin nimekkeellä suuri kysyntä tiettyyn aikaan)
* kellutukseen liittyvät tilastot (pitäisi voida seurata aineiston liikkumista kirjastojen välillä ja myös sitä, jos johonkin kertyy samaa nimekettä paljon)
* lainaajat ikäryhmittäin, postinumeroalueittain 
* lehtinimekkeiden lainamäärät (toimipistekohtaisesti)
* lainausten seuraaminen tunneittain toimipisteessä tietyllä aikavälillä, valittavana mitä viikonpäiviä raportti koskee 

*Lumme*

  * OKM-tilastokikkareajo neljännesvuosittain, ts. kolmen kk välein
  * toimipistekohtaiset ja luokka + genre+ kokoelmakohtaiset lainatilastot, esim. tieto siitä missä toimipisteessä lainataan eniten sotakirjallisuutta? Kuinka suuri prosenttiosuus luokan 15.9. tai 84.2JÄN kirjoista on kiertänyt lainassa viime vuonna? Millainen muutos lainauksessa on tapahtunut verrattuna hetkeen viisi vuotta sitten, prosentuaalisesti? Lainakiertoluvut? Onko musiikkiaineiston varastossa sijaitsevasta aineistosta lainattu koskaan mitään (varasto=hyllytarkenne)? Mitä 12-18-vuotiaat asiakkaat lainaavat eniten? Tietyn aineiston lainaus suhteessa muihin aineistoihin ko. aineiston kokoelman koko huomioiden. Kokoelman koko luokittain ja genreittäin ja hyllypaikoittain ja hyllytarkennettain (?) tiettynä ajanjaksona? Ja tietenkin luotettavasti varausten määrä, lainojen määrä etc tietyllä ajanjaksolla.
  * hankintasummat eroteltuna hyllypaikoittain, genreittäin, luokittain, aineistolajeittain -> auttaisi hankinnan reflektoinnissa, suunnittelussa ja raportoinnissa
  * lainausluvut hyllypaikoittain, luokittain, kielittäin, hyllytarkennetasolla, aineistolajeittain eri tavoin järjesteltynä ja vertailukelpoisina
  * omatoimikäyttödata suoraan Kohasta, menemättä esim. Mikroväylän portaaliin
  * lainaustilastot hyllytarkenteelta, esim. tilanahtaus, musiikin varasto
  * kellutustilasto (saisiko sen tiedon että jossain on tiettyä nimekettä ruuhkaksi asti)

*Siilinjärvi*
Siilinjärvellä ei ole lisätoiveita edellisiin verrattuna.
Tärkeintä on hyvät okm-perustilastot ja omatoimikäytön tilastot.

*Vaski*

Yhdessäkään vastauksessa ei mainittu tarvetta saada tietoja Kohasta suoraan johonkin toiseen kunnan tietojärjestelmään.

Kuukausi - ja vuositason lisäksi joissain kirjastoissa raportoidaan toimintaa neljännesvuosittain. Nyt osavuosirapotit joutuu ynnäilemään kuukausiraporteista.  Tässä yhteydessä erikseen mainittiin tarpeina:
* laina- ja lainaajamäärät
* kokoelmat
* hankinta- ja poistomäärät
  * jaoteltuna: kirjat / muu aineisto, lapset/aikuiset
* (e-aineistojen vastaavia lukuja kaivattiin myös, ei Koha-asiaa)

Kohan OKM-raportti
* tietenkin elintärkeä, mutta pidettiin hankalasti luettavana ja kammottavana käyttää, erityisesti sivuttaisskrollaaminen
* kaikilla ei myöskään ole sellaista osaamista, että tietoja pyörittelisi ketterästi Excelissä
* .ods-tiedostomuoto herätti epäilyksiä (avatessa Excel varoittelee mahdollisesti toimimattomista ominaisuuksista)
* erityisesti toivottiin mahdollisuutta hakea vain oman kunnan tiedot, ja että tiedot saisi haettua haluamaltaan aikaväliltä
* koulukirjastojen erittelyä kaivattiin, nyt kaikki samassa köntässä (toisaalta tiedettiin parannusta olevan jo tulossakin)
* hiukan liikaakin informaatiota sellaisiin tilanteisiin, kun tarvitsisi poimia vain tärkeimmät avainluvut (lainaus, kokoelman suuruus, aktiiviset asiakkaat)

Ylipäätään toivottiin mahdollisuutta helppokäyttöisiin raportteihin, joihin pystyy itse säätämään haluamansa hakuehdot ja tarpeelliset tulossarakkeet.
* tällä hetkellä ei oikein tiedetä edes mistä pitäisi aloittaa, jos haluaa vastauksia suht helppoihinkin kysymyksiin
* Tilastovelhoa tuskin oli moni käyttänytkään, jo jos oli, niin mysteeriksi oli jäänyt
* raporttien pudotusvalikoista voi poimia vain yhden vaihtoehdon, ei useita → haettava yksikkö kerrallaan, tai sitten koko kimppa
* erikseen toivottiin raportteja, joilla hakea tietoa varausten liikkumisesta toimipisteiden välillä (auttaisi kuljetusten suunnittelussa), sekä nykyistä yksityiskohtaisempia raportteja kokoelmatyön tarpeisiin

Useampikin vastaaja oli kiinnostunut PowerBI:n mahdollisuuksista.
* ainakin Turussa on kaupungilla laajempaakin tahtotilaa saada kuukausittaiset seurantatilastot PB-esitysmuotoon
* keskeiset Kohasta saatavat tiedot (lainat, hankinnat) yhdistettynä muihin avainlukuihin (kävijät, verkkokäynnit, tapahtumat+osallistujat)

Toiveiden tynnyri / visioita paremmasta maailmasta
* Olisi huippuhienoa, jos kävijätiedot ja lainausluvut saisi jotenkin kätevästi yhdistettyä ja seurattua reaaliaikaisesti. Miten paljon eilen meni lainoja ja kuinka monta kävi ja mihin aikoihin – kiinnostavat.

*Kyyti*

* ensilainat, uusinnat, automaattilainat toimipisteittäin
* ensilainat viikonpäivittäin tunneittain toimipisteittäin
* hankinnat, ensilainat, uusinnat, nidemäärät, poistot toimipisteittäin/kokoelmittain/hyllypaikoittain/aineistolajeittain/luokittain (1-4 numeron luokkatarkkuudella sekä valmiit tieto/kaunoluokkaryhmät)/kielittäin
* ensilainat, uusinnat asiakaslajeittain/ikäryhmittäin
* ensilainat, uusinnat postinumeroalueittain
* varausmäärät (ajanjaksolla tehdyt varaukset)
* varatuimmat ja lainatuimmat toimipisteittäin/kokoelmittain/hyllypaikoittain/aineistolajeittain/luokittain (1-4 numeron luokkatarkkuudella sekä valmiit tieto/kaunoluokkaryhmät)/kielittäin
* lista nimekkeistä, joita ei ole kirjaston kokoelmassa ja joita on varattu sinne eniten muista kirjastoista
* kuljetustilastot (nidemäärät kotikirjasto/aineistolaji/luokka/hyllypaikka/kokoelma)

* ei ilmoitettu tarpeita siirtää dataa kuntien/kaupunkien järjestelmiin

* okm-tilastoista kaivataan myös kuntakohtaista kuukausittaista dataa, esim. lainanneiden asiakkaiden määrää kuntatasolla ei voi laskea kunnan eri kirjastopisteiden lainanneiden asiakkaiden määrästä.