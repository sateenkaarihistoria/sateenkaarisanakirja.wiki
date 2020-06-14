# 1. Repositorion kloonaus
Voit kloonata repositorion itsellesi valitsemalla repositorion etusivulta painikkeen "Clone or Download", jolloin avautuu repositorion linkin sisältävä dialogi. Kopioi linkki talteen, ja omalla koneellasi (git tulee olla asennettuna), syötä komento:
`git clone <linkki repositorioon>`

# 2. Riippuvuuksien ja kirjastojen asennus
## 2. a) NodeJS/Express -riippuvuudet
Siirry projektin juurihakemistoon, ja asenna `package.json` -tiedostossa määritellyt riippuvuudet komennolla:
`npm install`.
## 2. b) React -riippuvuudet
Siirry projektin juurihakemistosta React-alisovelluksen hakemistoon client/. Asenna `package.json` -tiedostossa määritellyt riippuvuudet komennolla:
`npm install`.

# 3. PostgreSQL asennus
Asenna PostgreSQL lokaalisti. Kopioi `luontilauseet.sql`-tiedoston sisältö leikepöydälle. Avaa `psql`-komentorivisovellus, ja liitä leikepöydältä luontilauseet, jolloin luodaan tietokanta ja sen taulut lokaaliin PostgreSQL-ympäristöön.

# 4. Ympäristömuuttujien määritys
`.env`-tiedostossa tulee olla määriteltynä seuraavat lokaalit muuttujat:
* `DB_HOST=localhost`
* `DB_USER=<käyttäjänimesi lokaaliin PostgreSQL tietokantaan>`
* `DB_PASS=<salasanasi lokaaliin PostgreSQL tietokantaan>`
* `DB_DATABASE=<tietokannan nimi, oletuksena sanat jos et muuttanut luontilauseet.sql tiedostoa>`
* `DB_PORT=5432`
* `JWT_SECRET=<JWT-tokenin kryptaukseen tarvittava secret, tämän voit itse määritellä>`
* `SALTROUNDS=12`

# 5. Backend-sovelluksen käynnistäminen lokaalisti
NodeJS/Express -backend-sovellus käynnistetään projektin juurikansiossa komennolla. `node server.js`. Sovellus käynnistyy porttiin 8000.

# 6. Frontend/UI-sovelluksen käynnistäminen lokaalisti
React-sovellus käynnistetään siirtymällä projektin juurihakemistosta alikansioon client/, jossa syötetään komento `npm start`. React sovellus käynnistyy porttiin 3000.