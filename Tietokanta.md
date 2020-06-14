Rainbow Dictionary -sovelluksen tietokanta on relaatiotietokanta, jonka tietokantajärjestelmänä toimii PostgreSQL. Tietokanta koostuu yhdeksästä tietokantataulusta ja seitsemästä liitostaulusta. Tässä dokumentissa taulujen nimet on **lihavoitu** ja attribuuttien nimet on merkitty _kursiivilla_. Tietokannan ER-kaavio ja SQL-kaavio ovat omalla sivullaan osoitteessa [https://github.com/sateenkaarihistoria/sateenkaarisanakirja/wiki/Tietokantakaaviot](https://github.com/sateenkaarihistoria/sateenkaarisanakirja/wiki/Tietokantakaaviot).
### hakusana
Taululla **hakusana** on attribuutit `id`, `sana` ja `sanaluokka`. _Id_ on tietueen yksilöivä uniikki numero. _Sana_ on hakusanaa kuvaava sana, sanapari tai fraasi. _Sanaluokka_ kuvaa hakusanan sanaluokkaa, mikäli sillä on sanaluokka. _Sana_ ja _sanaluokka_ on uniikki yhdistelmä, jolloin täsmälleen samaa hakusanaa ei voi tallentaa tietokantaan kahdesti.
### ilmentyma
Taulu **ilmentyma** kuvaa hakusanojen ilmentymiä. Taulun tietueilla on attribuutit `id`, `sana_id`, `lause`, `paivays`, `sivunumero`, `hs_osio`, `tyyli`, `kayttoala`, `selite`, `viesti` ja `valmis`. _Id_ on tietueen yksilöivä uniikki numero. _Sana_id_ on **hakusana**-tauluun viittaava vierasavain, joka kertoo mitä hakusanaa ilmentymä edustaa. _Lause_ on lehdestä valittu esimerkkilause, jossa esiintyy ilmentymän edustama hakusana. _Paivays_ on date-tyyppinen attribuutti, joka kuvaa milloin ilmentymä on esiintynyt julkaisussa. _Sivunumero_ on 13 merkkiä pitkä koodi (esim. ”HS19050102013”), joka kertoo koska ja millä sivulla ilmentymä on esiintynyt. _Hs_osio_ kertoo missä Helsingin Sanomien osiossa ilmentymän sisältämä uutinen on julkaistu. _Tyyli_ kertoo millaista tyyliä ilmentymä edustaa. _Kayttoala_ kuvaa ilmentymän käyttöalan. _Selite_ kuvaa nykykielellä, mitä ilmentymän edustamalla käsitteellä tarkoitetaan. _Viesti_ on tekstimuotoinen attribuutti, jonka avulla sovellukseen sisältöä syöttävät tutkijat voivat jättää muistiinpanoja tietueisiin. _Valmis_ on boolean-tyyppinen attribuutti, joka kuvaa onko tietue valmis julkaistavaksi. _Sana_id_, _lause_, _paivays_, _sivunumero_, _hs_osio_, _tyyli_, _kayttoala_ ja _selite_ on uniikki yhdistelmä, jolloin täsmälleen samaa ilmentymää ei voi tallentaa tietokantaan kahdesti.
### asiasana
Taululla **asiasana** on attribuutit `id` ja `kuvaus`. _Id_ on tietueen yksilöivä uniikki numero. _Kuvaus_ on vakioitu nykykäsite, jonka avulla voi etsiä muita samaan aihepiiriin liittyviä tietueita. _Kuvaus_ voi olla yksittäinen sana, sanapari tai fraasi. _Kuvaus_ on uniikki attribuutti, joten samaa asiasanaa ei voi tallentaa tietokantaan kahdesti.
### edustaa
Liitostaululla **edustaa** on vierasavaimina toimivat attribuutit `asiasana_id` ja `ilmentyma_id` ja se yhdistää ilmentymät asiasanoihin id-arvojen perusteella.
### organisaatio
Taululla **organisaatio** on attribuutit `id` ja `nimi`. _Id_ on tietueen yksilöivä uniikki numero. _Nimi_ on organisaation nimi ja se on uniikki attribuutti, jolloin samaa organisaatiota ei voi tallentaa tietokantaan kahdesti.
### tapahtuma
Taululla **tapahtuma** on attribuutit `id`, `nimi`, `luonne`, `paivays`, `viesti`, `valmis` ja `organisaatio_id`. _Id_ on tietueen yksilöivä uniikki numero. _Nimi_ kuvaa tapahtuman nimeä. _Luonne_ kuvaa tapahtuman luonnetta. _Paivays_ kuvaa milloin tapahtumasta on uutisoitu. _Viesti_ on tekstimuotoinen attribuutti, jonka avulla sovellukseen sisältöä syöttävät tutkijat voivat jättää muistiinpanoja tietueisiin. _Valmis_ on boolean-tyyppinen attribuutti, joka kuvaa onko tietue valmis julkaistavaksi. _Organisaatio_id_ on **organisaatio**-tauluun viittaava vierasavain, joka kertoo mihin organisaatioon tapahtuma liittyy. _Nimi_, _luonne_, _paivays_ ja _organisaatio_id_ on uniikki yhdistelmä, jolloin täsmälleen samaa tapahtumaa ei voi tallentaa tietokantaan kahdesti.
### liittyy
Liitostaululla **liittyy** on vierasavaimina toimivat attribuutit `asiasana_id` ja `tapahtuma_id` ja se yhdistää tapahtumat asiasanoihin id-arvojen perusteella.
### org_toimii
Liitostaululla **org_toimii** on vierasavaimina toimivat attribuutit `organisaatio_id` ja `sijainti_id` ja se yhdistää organisaatiot sijainteihin id-arvojen perusteella.
### sijainti
Taululla **sijainti** on attribuutit `id`, `maa` ja `paikkakunta`. _Id_ on tietueen yksilöivä uniikki numero. _Maa_ on yksittäisen maan nimi. _Paikkakunta_ on maassa sijaitsevan paikkakunnan nimi. _Maa_ ja _paikkakunta_ on uniikki yhdistelmä, jolloin täsmälleen samaa sijaintia ei voi tallentaa tietokantaan kahdesti.
### henkilo
Taululla **henkilo** on attribuutit `id`, `etunimi`, `sukunimi` ja `ammattinimike`. _Id_ on tietueen yksilöivä uniikki numero. _Etunimi_ kuvaa henkilön etunimeä. _Sukunimi_ kuvaa henkilön sukunimeä. _Ammattinimike_ kuvaa henkilön ammattia. _Etunimi_, _sukunimi_ ja _ammattinimike_ on uniikki yhdistelmä, jolloin täsmälleen samaa henkilöä ei voi tallentaa tietokantaan kahdesti.
### toimii_henkilo
Liitostaululla **toimii_henkilo** on vierasavaimina toimivat attribuutit `henkilo_id` ja `sijainti_id` ja se yhdistää henkilöt sijainteihin id-arvojen perusteella.
### teos
Taululla **teos** on attribuutit `id`, `nimi`, `lajityyppi`, `viesti` ja `valmis`. _Id_ on tietueen yksilöivä uniikki numero. _Nimi_ kuvaa teoksen nimeä. _Lajityyppi_ kuvaa mitä lajityyppiä teos edustaa. _Viesti_ on tekstimuotoinen attribuutti, jonka avulla sovellukseen sisältöä syöttävät tutkijat voivat jättää muistiinpanoja tietueisiin. _Valmis_ on boolean-tyyppinen attribuutti, joka kuvaa onko tietue valmis julkaistavaksi. _Nimi_ ja _lajityyppi_ on uniikki yhdistelmä, jolloin täsmälleen samaa teosta ei voi tallentaa tietokantaan kahdesti. 
### tekee
Liitostaululla **tekee** on vierasavaimina toimivat attribuutit `henkilo_id` ja `teos_id` ja se yhdistää henkilöt teoksiin id-arvojen perusteella.
### sisaltaa
Liitostaululla **sisaltaa** on vierasavaimina toimivat attribuutit `asiasana_id` ja `teos_id` ja se yhdistää teokset asiasanoihin id-arvojen perusteella.
### tapahtuu_teos
Liitostaululla **tapahtuu_teos** on vierasavaimina toimivat attribuutit `sijainti_id` ja `teos_id` ja se yhdistää teokset sijainteihin id-arvojen perusteella.
### kayttaja
Taululla **kayttaja** on attribuutit `id`, `nimi`, `salasana` ja `rooli`. _Id_ on tietueen yksilöivä uniikki numero. _Nimi_ on käyttäjän nimi tai nimimerkki. _Salasana_ on käyttäjän salasana. _Rooli_ kuvaa käyttäjän roolia järjestelmän näkökulmasta. Vaihtoehtoiset roolit ovat ”admin” tai ”tutkija”. _Nimi_ on uniikki attribuutti, joten tietokannassa ei voi olla kahta käyttäjää samalla nimellä.
