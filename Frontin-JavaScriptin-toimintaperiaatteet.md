Tämän osion tarkoitus on esitellä projektin JavaScript-rakenne ja siihen liittyviä muutamia mahdollisia kehitysideoita. JQuery on ainoa ulkoinen kirjasto, jota on käytetty ja sitäkin hyvin maltillisesti. Projekti on käytännössä rakennettu ilman frameworkkia, jonka takia rakenne voi olla melko uniikki. Lähtökohtaisesti rakenne on olemassa ensisijaisesti testaamista helpottavana asiana ja vasta toissijaisesti selkeyttävänä.


# JavaScript-tiedostot

Kaikki JavaScript-tiedostot sijaitsevat kansiossa `js`.

Tiedostoilla on melko monimutkainen hierarkia, joka määrää niiden latausjärjestyksen. Käytännössä tämä järjestys on kirjoitettu suoraan tiedostoon `config.yml`, joka on projektin juurella. Ensimmäisenä tulee tiedosto `common.js`, jonka on määrä sisältää tietoa, joista muut JavaScriptin funktiot saattavat olla riippuvaisia. Viimeisenä ladataan tiedosto `init.js`, jonka tarkoituksena käynnistää funktioita ja luoda luokista ilmentymiä.

Käytännössä kaikki tiedostot lukuunottamatta tiedostoja `init.js` ja `common.js` ovat yksinkertaisia luokkia. Yksinkertaisia siinä mielessä, että luokkilla ei ole tehty perintää ja useimmista luokista on tehty ainoastaan yksi ilmentymä, eli luokat olisivat voineet olla täysin staattisiakin. `Session` luokka, jonka koodi on `session.js` tiedostossa, on projektin ainoa kokonaan staattinen luokka ja se on staattinen ainoastaan kokeilumielessä. Ovatko projektin luokat staattisia vai ei, ei näyttisi olevan mitään ihmeellistä eroa tässä projektissa.

Jokainen funktio voisi siis olla globaalinen, mutta luokkamalli on otettu käyttöön lähinnä selkeyden takia. Ilmentymiä saatetaan luoda toisten luokkien sisällä ja JavaScript-tiedostoja saatetaan ladata myös tapauskohtaisesti riippuen siitä, millä sivuilla käyttäjä on.

Joissain JavaScript tiedostoista on JSDoc, jonka avulla voi perehtyä yksityiskohtaisemmin tiedoston toimintaan. Tässä kuitenkin vielä listataan tärkeimmät tiedostot ja niiden tarkoitukset.


## common.js

Sisältää kaksi toisistaan hyvin poikkeavaa tarkoitusta. Se rikastuttaa Document-luokkaa evästeiden käsittelyyn liittyvillä funktioilla. Syy miksi siellä on sekä HTMLDocument- ja Document-luokka johtuu siitä, että toinen liittyy Microsoftin selaimiin, joilla on muista selaimista poiketen erilainen nimi Document-luokalle.

Toinen tarkoitus on automatisoida linkit sen mukaan, missä ympäristössä on, eli mitä palvelinta frontin tulisi käyttää.


## button.js

Luo tehtäviin nappulat, joiden avulla opiskelija voi merkata tehtävät tehdyksi. Luokan nimi voi olla hieman harhaanjohtava, sillä sen vastuulla on tehtävänappien toiminnallisuuden lisäksi muitakin tärkeitä tehtäviä, kuten selattavan kurssin tietojen asettaminen, oppilaan tehtävien hakeminen sekä tehtyjen tehtävien värittäminen. Ohjelma suorittaa eri funktioita riippuen siitä, onko käyttäjä oppilas vai opettaja. `button.js`:n konstruktoriin asetetaan aina selattavan kurssin kurssiavain ja kurssi-id, mikäli oppilas tai opettaja on kurssilla. `button.js`:n on oltava ladattu, ennen kuin muut luokat voivat käyttää sen funktioita. Asynkronisuusongelmat voidaan ratkaista luomalla ilmentymiä suoraan `button.js`:n sisälle, kuten ScheduleManager-luokka tekee.


## view.js

Kaikkien luokkien tulisi tehdä DOM-manipulointia tämän kautta. Helpottaa testaamista, josta lisää "Testaaminen" osiossa. `view.js` funktiot ottavat parametreina dataa, joka suoraan näytetään (mahdollisesti iteroinnin jälkeen). Tiedon käsittely ja analysointi tapahtuu muissa luokissa, jonka jälkeen View-ilmentymä kutsutaan piirtämään tieto HTML-dokumenttiin.


## session.js

Pyrkii pitämään evästeet ajantasalla palvelimen session kanssa, eli periaatteessa peilaa palvelimen sessiota. Evästeitä on huomattavasti helpompi käsitellä, eikä sen ansiosta tarvitse ottaa jatkuvasti yhteyttä palvelimeen. Muiden luokkien ilmentymät voivat kysyy suoraan Sessiolta tai evästeistä esimerkiksi kirjautuneen käyttäjän etunimeä tai oppilas-statusta, ottamatta yhteyttä palvelimeen.


## backend.js

Sisältää kolme funktiota: `post()`, `get()` ja `delete()`. Koska palvelin toimii REST:mäisesti, nämä funktiot sopivilla argumenteilla riittävät kaikkeen kommunikaatioon palvelimen kanssa. Muuttuja `BACKEND_BASE_URL` määritetään tiedostossa `common.js`.

`backend.js`:n kautta tehtävät kutsut palauttavat aina [Promisen](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) ja ne päätyvät joko *fulfilled* tai *rejected*-tilaan. Tätä ominaisuutta voi käyttää hyödyksi asynkronisten kutsujen hallitsemiseksi. Likimain kaikki frontendin palvelinkutsut käyttävät `backend.js`:ää kutsuihin.

## scoreboard.js

Luokan vastuulla on tulostaulun luominen oppilaalle sekä opettajalle. Luokkaan liittyy läheisesti `fullscreen.js`, jonka vastuulla on tulostaulun avaaminen uudella välilehdellä. `scoreboard.js` on "herkkä" siinä mielessä, että se ei kykene näyttämään tulostaulua, jos palvelimelta saadaan vähänkin virheellistä dataa. Kehityksen aikana muutamaan kertaan kävi niin, että development-palvelimen (Heroku) data meni solmuun, eikä `scoreboard.js` osannut näyttää tulostaulua. Tämä korjaantui palvelimen datan resetoinnilla.

`scoreboard.js`:n toiminnan kannalta on myös kriittistä, että materiaalin tehtävät on synkronoitu frontendin ja backendin välillä. Tulostaulu saattaa hajota, jos jommassa kummassa on enemmän tehtäviä. Frontend hakee tehtävät aina tulostaulua tehdessä käyttämällä luokkaa `exercises.js`, mikä hakee kurssin tehtävät frontendistä kurssisivuilta.

## numbering.js

Luokan vastuulla on tehtävien numerointi. Tehtävänumerot eivät ole kovakoodattuja, vaan ne luodaan "lennosta" aina sivua ladattaessa. Tämä tiedosto on vanhasta forkatusta MOOC-sivustosta, eikä ole meidän tekemä. Luokkaan liittyy läheisesti `numbering4print.js`, ilmeisesti print.html-sivuja varten, mutta se ei näytä toimivan suunnitellulla tavalla.

## Vanhat/Uudet JavaScript-tiedostot

JavaScript-tiedostot, jotka tulivat vanhan, forkatun MOOC-alustan mukana

* `jquery-ui.js`
* `jquery.js`
* `material.js`
* `menu.js`
* `mooc.js`
* `numbering.js`
* `numbering4print.js`

JavaScript-tiedostot, jotka lisättiin ohjelmistotuotantoprojektin aikana

* `/button/button.js`
* `backend.js`
* `common.js`
* `course.js`
* `courselist.js`
* `exercises.js`
* `fullscreen.js`
* `init.js`
* `join_course.js`
* `scheduleCheckbox.js`
* `scheduleManager.js`
* `scoreboard.js`
* `session.js`
* `sorttable.js`
* `statistics.js`
* `view.js`

# Kommunikointi palvelimen kanssa

Kaikki frontendin ja backendin välinen kommunikointi tapahtuu REST-mallin mukaisesti. Data on aina JSON-muodossa. Kutsujen JSON-formaatti on määritelty tarkemmin Backend-API-dokumentaatiossa.

Palvelin palauttaa virheilmoituksia, mikäli kutsu ei onnistu tai käyttäjällä ei ole oikeuksia hakea dataa yms. Nämä kutsut päätyvät aina `backend.js`:ssä *rejected*-tilaan.

# Autentikointi ja sessio

Kirjautuminen tapahtuu Googlen avustuksella. Käytännössä palvelin kysyy Googlelta, tunteeko tämä kyseisen henkilön. Jos Googleen ei ole aikaisemmin kirjautunut, Google pyytää käyttäjää tunnistautumiaan salasanalla. Tämän jälkeen palvelin saa Googlelta henkilön etu- ja sukunimen, sekä sähköpostin ja luo palvelimella käyttäjälle session. Jos palvelin huomaa, että käyttäjä ei ole aikaisemmin käyttänyt palvelua, se lisää käyttäjän tietokantaansa. Rekisteröiti- ja kirjautumistapahtuma ovat käyttäjälle lähes identtinen tapahtuma.

Uloskirjautuminen poistaa palvelimen session. Kannattaa huomata, että Googleen ollaan todennäköisesti edelleen kirjauduttu. Googlea tarvitaan ainoastaan kirjautumisen yhteydessä, mutta sen jälkeen Googlella ei ole enää mitään tekemistä (ohtu) palvelun kanssa. Google- ja Ohtupalvelu toimivat siis erikseen.

Autentikoimiseen liittyviä asetuksia voi hallita osoitteessa [console.developer.google.com](console.developer.google.com). Kirjautumistunnuksena käytä projektin omaa Google-tunnusta. Hallintapaneelissa voidaan asettaa frontin ja backendin osoitteita. Jos osoitteet muuttuvat, tulee nämä tiedot päivittää myös Googlelle. Muuten kirjautuminen ei enää toimi.

Palvelin käyttää kirjautumiseen gemiä devise, ominiauth ja omniauth-auth2-googlea.


# Projektiin liittyvät asetukset

Porjekti käyttää linttaukseen (eng. linting) eslinttiä. Konfiguraatiotiedosto on `.eslintrc.js`.

Tern on JavaScriptin automaattinen täydentäjä/ehdottaja, joka on mahdollista saada joihinkin editoreihin. Jotkut editorit antavat täydennyksen myös ilman terniä. Ternin konfiguraatio on tiedostossa `.tern-project`.

Projekti on löyhästi node-projekti. Asennettuja paketteja voi katsoa tiedostosta `package.json`.

# Testaaminen

Testit käynnistetään projektin juurikansiosta komennolla `npm test`, joka on npm-scripti. Scripti on tiedostossa `package.json`. Testauksen moottorina on käytetty Karmaa ja frameworkkina Jasminea. Testaukseen liittyvät configuraatiot ovat `karma.conf.js` tiedostossa, ja testitiedostot sijaitsevat `js/_test/*` kansiossa. Kannattaa huomioida, että testien latausjärjestyksellä on väliä, ja se on muokattavissa Karman configuraatiotiedostossa. Käytännössä ensin ladataan jquery, koska jotkut tiedostot ovat siitä riippuvaisia. Tämän jälkeen kaikki normaalit tiedostot ja vasta sitten testitiedostot.

Kansiosta `_coverage` löytyy testiin liittyvät statistiikat, kuten kattavuus ja laatu.

Projekti on frontin testaamisen suhteen jäänyt vähän vajaaksi, mutta rakenne on melko valmis. `view.js` sisältää ainoastaan DOM-puuta manipuloivaa koodia, jonka ansiosta ainoastaan sitä varten tarvitsee kirjoittaa ns. fixtureja, eli pieniä HTML-pätkiä. Käytännössä tämä yleensä tarkoittaa yhtä DIV-elementtiä, jolla on jokin ID. `view.test.js` tarkistaa fixtureiden avulla manipuloiko `view.js` funktio (fixture) DOM-rakennetta oikein.

Koska kaikki liikenne tapahtuu `backend.js` tiedostossa, joka on hyvin pieni, voidaan backend-luokka mockata. Käytännössä tämä tapahtuu siten, että funktion sisälle luodaan paikallinen backend-luokka, joka antaa ennaltamäärättyä hard code dataa. `backend.js` käyttää suurimmaksi osaksi jo hyvin tunnettuja ja käytettyjä natiiveja JavaScript-funktioita, jonka takia kyseisen luokan testaaminen on jätetty tarpeettomana.

Loput luokat, eli muut kuin Backend ja View, sisältävät lähinnä logiikkaa, jota on erikseen helppo testata.

Selenium-testejä, eli käyttäjän simulointia on tehty hyvin vähän. Se on jätetty vähemmälle sen takia, että ulkoasu on saattanut muuttua, jonka takia olisi testejä joutunut kirjoittamaan uudelleen. Tiedoston `view.js` testaaminen on ajanut lähes samaa asiaa.


# Jatkokehitysideoita

Projekti on kärsinyt eniten asynkronisista ongelmista ja erittäin vapaasta rakenteesta. Projektin muuttaminen Reactiksi on käynyt mielessä, mutta totesimme, että ehkä aikaa ei riitä Reactin opetteluun, koska ominaisuuksia oli saatava nopeasti valmiiksi. On kuitenkin arvioita, että monet vastaan tulleet ongelmat olisivat saattaneet olla triviaaleja, jos taustalla olisi käytetty kunnollista kehystä (frameworkkia).

Tämä projekti kannattaa ensitöiksi muuttaa Reactiksi tai vastaavaksi ja vasta sitten jatkokehittää.