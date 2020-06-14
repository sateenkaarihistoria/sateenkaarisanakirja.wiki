# Sovelluksen avoimet reitit:
POST-pyyntö osoitteeseen `/api/kayttaja/admin` luo yhden Admin-nimisen käyttäjän vapaavalintaisella salasanalla. Reitti odottaa saavansa pyynnön body-osassa JSON-objektin, jossa on käyttäjätilin _salasana_. Reitti hylkää pyynnön, jos tietokannassa on jo olemassa Admin-niminen käyttäjä. Reitti on tarkoitettu sovelluksen käyttöönottovaiheessa Admin-tilin automaattiseen luontiin.

POST-pyyntö osoitteeseen `/login` kirjaa käyttäjän sisään sovellukseen. Reitti odottaa saavansa pyynnön body-osassa JSON-objektin, jossa on _nimi_ ja _salasana_. 

GET-pyyntö osoitteeseen `/api/hakusana` palauttaa kaikki tietokannassa olevat hakusanat ja niiden ilmentymät.

GET-pyyntö osoitteeseen `/api/hakusana/:id` palauttaa yhden tietokannassa olevan hakusanan. Reitti odottaa saavansa pyynnön parametrinä halutun hakusanan _id_:n.

GET-pyyntö osoitteeseen `/api/organisaatio` palauttaa kaikki tietokannassa olevat organisaatiot ja niiden tapahtumat.

GET-pyyntö osoitteeseen `/api/organisaatio/:id` palauttaa yhden tietokannassa olevan organisaation. Reitti odottaa saavansa pyynnön parametrinä halutun organisaation _id_:n.

GET-pyyntö osoitteeseen `/api/kulttuuriteos` palauttaa kaikki tietokannassa olevat kulttuuriteokset ja niiden tekijät.

GET-pyyntö osoitteeseen `/api/henkilo/:id` palauttaa yhden tietokannassa olevan kulttuuriteoksen tekijän. Reitti odottaa saavansa pyynnön parametrinä halutun henkilön _id_:n.

# Sovelluksen suojatut reitit
Kaikki seuraavat reitit vaativat, että käyttäjä lähettää pyynnön mukana voimassa olevan ja oikein muotoillun JWT-tokenin. Osa käyttäjiin liittyvistä reiteistä vaatii myös käyttäjältä erityisiä käyttöoikeuksia.

## Käyttäjiin liittyvät reitit:
GET-pyyntö osoitteeseen `/api/kayttaja` palauttaa kaikki tietokannan käyttäjät. Reitti vaatii, että käyttäjällä on admin-oikeudet, muutoin pyyntö hylätään.

GET-pyyntö osoitteeseen `/api/kayttaja/:id` palauttaa yhden käyttäjän tiedot. Reitti vaatii, että käyttäjällä on admin-oikeudet tai että käyttäjä on tilin omistaja, muutoin pyyntö hylätään. Reitti odottaa saavansa pyynnön parametrinä halutun käyttäjän _id_:n.

POST-pyyntö osoitteeseen `/api/kayttaja` lisää yhden uuden käyttäjän tietokantaan. Reitti vaatii, että käyttäjällä on admin-oikeudet, muutoin pyyntö hylätään. Reitti odottaa saavansa pyynnön body-osassa JSON-objektin, jossa on _nimi_, _salasana_ ja _rooli_. Salasanan tulee olla minimissään 8 merkkiä pitkä ja roolin sallitut vaihtoehdot ovat ”admin” tai ”tutkija”.

PUT-pyyntö osoitteeseen `/api/kayttaja/:id` muuttaa yhden käyttäjän tietoja. Reitti vaatii, että käyttäjällä on admin-oikeudet, muutoin pyyntö hylätään. Reitti odottaa saavansa pyynnön parametrinä halutun käyttäjän _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _nimi_ ja _rooli_.

PUT-pyyntö osoitteeseen `/api/kayttaja/oma/:id` muuttaa yhden käyttäjän nimen ja salasanan. Reitti vaatii, että käyttäjä on tilin omistaja, muutoin pyyntö hylätään. Reitti odottaa saavansa pyynnön parametrinä halutun käyttäjän _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _nimi_, _vanhaSalasana_ ja _uusiSalasana_. Vanhan salasanan tulee täsmätä tietokannassa olevaan käyttäjän salasanaan, muutoin pyyntö hylätään. Salasanan tulee olla minimissään 8 merkkiä pitkä.

DELETE-pyyntö osoitteeseen `/api/kayttaja/:id` poistaa yhden käyttäjän tietokannasta. Reitti vaatii, että käyttäjällä on admin-oikeudet tai että käyttäjä on tilin omistaja. Reitti odottaa saavansa pyynnön parametrinä halutun käyttäjän _id_:n.

## Hakusanoihin liittyvät reitit:
POST-pyyntö osoitteeseen `/api/hakusana `lisää tietokantaan yhden hakusanan ja sen ilmentymän. Jos hakusana on jo olemassa, niin olemassa olevalle hakusanalle lisätään yksi uusi ilmentymä. Reitti odottaa saavansa pyynnön body-osassa JSON-objektin, jossa on _hs_osio_, _paivays_, _sana_, _selite_, _sanaluokka_, _tyyli_, _kayttoala_, _lause_, _kuvaus_, _viesti_ ja _valmis_.

PUT-pyyntö osoitteeseen `/api/hakusana/:id` muuttaa yhden hakusanan tietoja. Reitti odottaa saavansa pyynnön parametrinä halutun hakusanan _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _sana_ ja _sanaluokka_.

DELETE-pyyntö osoitteeseen `/api/hakusana/:id` poistaa yhden hakusanan ja kaikki sen ilmentymät. Reitti odottaa saavansa pyynnön parametrinä halutun hakusanan _id_:n.

PUT-pyyntö osoitteeseen `/api/ilmentyma/:id` muuttaa yhden ilmentymän tietoja. Reitti odottaa saavansa pyynnön parametrinä halutun ilmentymän _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _hs_osio_, _paivays_, _selite_, _tyyli_, _kayttoala_, _lause_, _kuvaus_, _viesti_ ja _valmis_.

DELETE-pyyntö osoitteeseen `/api/ilmentyma/:id` poistaa yhden ilmentymä ja hakusanan, johon se liittyy, mikäli ilmentymä oli hakusanan viimeinen ilmentymä. Reitti odottaa saavansa pyynnön parametrinä halutun ilmentymän _id_:n.

## Organisaatioihin liittyvät reitit:
POST-pyyntö osoitteeseen `/api/organisaatio` lisää tietokantaan yhden organisaation ja siihen liittyvän tapahtuman. Jos organisaatio on jo olemassa, niin olemassa olevalle organisaatiolle lisätään uusi tapahtuma. Reitti odottaa saavansa pyynnön body-osassa JSON-objektin, jossa on _org_nimi_, _maa_, _paikkakunta_, _tapahtuma_nimi_, _luonne_, _paivays_, _kuvaus_, _viesti_ ja _valmis_.

PUT-pyyntö osoitteeseen `/api/organisaatio/:id` muuttaa yhden organisaation tietoja. Reitti odottaa saavansa pyynnön parametrinä halutun organisaation _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _org_nimi_, _maa_ ja _paikkakunta_.

DELETE-pyyntö osoitteeseen `/api/organisaatio/:id` poistaa yhden organisaation ja kaikki sen tapahtumat. Reitti odottaa saavansa pyynnön parametrinä halutun organisaation _id_:n.

PUT-pyyntö osoitteeseen `/api/tapahtuma/:id` muuttaa yhden tapahtuman tietoja. Reitti odottaa saavansa pyynnön parametrinä halutun tapahtuman _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _tapahtuma_nimi_, _luonne_, _paivays_, _kuvaus_, _viesti_ ja _valmis_.

DELETE-pyyntö osoitteeseen `/api/tapahtuma/:id` poistaa yhden tapahtuman ja organisaation, johon se liittyy, mikäli tapahtuma oli organisaation viimeinen tapahtuma. Reitti odottaa saavansa pyynnön parametrinä halutun tapahtuman _id_:n.

## Kulttuuriteoksiin liittyvät reitit:
POST-pyyntö osoitteeseen `/api/kulttuuriteos` lisää tietokantaan yhden kulttuuriteoksen ja sen tekijän. Jos tekijä on jo olemassa, niin olemassa olevalle tekijälle lisätään uusi teos. Reitti odottaa saavansa pyynnön body-osassa JSON-objektin, jossa on _etunimi_, _sukunimi_, _ammattinimike_, _henkilo_maa_, _henkilo_paikkakunta_, _nimi_, _lajityyppi_, _teos_maa_, _teos_paikkakunta_, _kuvaus_, _viesti_ ja _valmis_.

PUT-pyyntö osoitteeseen `/api/kulttuuriteos/:id` muuttaa yhden kulttuuriteoksen tietoja. Reitti odottaa saavansa pyynnön parametrinä halutun kulttuuriteoksen _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _kuvaus_, _teos_maa_, _teos_paikkakunta_, _nimi_, _lajityyppi_, _viesti_ ja _valmis_.

DELETE-pyyntö osoitteeseen `/api/kulttuuriteos/:id` poistaa yhden kulttuuriteoksen ja tekijän, johon se liittyy, mikäli teos oli tekijän viimeinen teos. Reitti odottaa saavansa pyynnön parametrinä halutun kulttuuriteoksen _id_:n.

PUT-pyyntö osoitteeseen `/api/henkilo/:id` muuttaa yhden kulttuuriteoksen tekijän tietoja. Reitti odottaa saavansa pyynnön parametrinä halutun henkilön _id_:n sekä pyynnön body-osassa JSON-objektin, jossa on _etunimi_, _sukunimi_, _ammattinimike_, _henkilo_maa_ ja _henkilo_paikkakunta_.

DELETE-pyyntö osoitteeseen `/api/henkilo/:id` poistaa yhden kulttuuriteoksen tekijän sekä kaikki häneen liittyvät teokset. Reitti odottaa saavansa pyynnön parametrinä halutun henkilön _id_:n.

## Reitit datan syötön ennakoivaa tekstinsyöttöä varten:
Seuraavat reitit palauttavat tietokannasta sisältöjä, joita käytetään ennakoivan tekstinsyötön apuna uutta dataa sovellukseen lisättäessä.

GET-pyyntö osoitteeseen `/api/sanalomake` palauttaa kaikki tietokannan hakusanoihin ja ilmentymiin liittyvät sisällöt, jotta niitä voidaan ehdottaa käyttäjälle vaihtoehtoina uutta dataa syötettäessä.

GET-pyyntö osoitteeseen `/api/kulttuuriteoslomake` palauttaa kaikki tietokannan henkilöihin ja kulttuuriteoksiin liittyvät sisällöt, jotta niitä voidaan ehdottaa käyttäjälle vaihtoehtoina uutta dataa syötettäessä.

GET-pyyntö osoitteeseen `/api/organisaatiolomake` palauttaa kaikki tietokannan organisaatioihin ja tapahtumiin liittyvät sisällöt, jotta niitä voidaan ehdottaa käyttäjälle vaihtoehtoina uutta dataa syötettäessä.
