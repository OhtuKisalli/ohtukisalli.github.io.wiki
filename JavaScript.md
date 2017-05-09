Tämän osion tarkoitus on esitellä projektin JavaScript-rakenne ja siihen liittyviä muutamia mahdollisia kehitysideoita. JQuery on ainoa ulkoinen kirjasto, jota on käytetty ja sitäkin hyvin maltillisesti. Projekti on käytännössä rakennettu ilman frameworkkia, jonka takia rakenne voi olla melko uniikki. Lähtökohtaisesti rakenne on olemassa ensisijaisesti testaamista helpottavana asiana ja vasta toissijaisesti selkeyttävänä.


# JavaScript-tiedostot

Kaikki JavaScript-tiedostot sijaitsevat kansiossa `js`.

Tiedostoilla on melko monimutkainen hierarkia, joka määrää niiden latausjärjestyksen. Käytännössä tämä järjestys on kirjoitettu suoraan tiedostoon `config.yml`, joka on projektin juurella. Ensimmäisenä tulee tiedosto `common.js`, jonka on määrä sisältää tietoa, joista muut JavaScriptin funktiot saattavat olla riippuvaisia. Viimeisenä ladataan tiedosto `init.js`, jonka tarkoituksena käynnistää funktioita ja luoda luokista ilmentymiä.

Käytännössä kaikki tiedostot lukuunottamatta tiedostoja `init.js` ja `common.js` ovat yksinkertaisia luokkia. Yksinkertaisia siinä mielessä, että luokkilla ei ole tehty perintää ja useimmista luokista on tehty ainoastaan yksi ilmentymä, eli luokat olisivat voineet olla täysin staattisiakin. `Session` luokka, jonka koodi on `session.js` tiedostossa, on projektin ainoa kokonaan staattinen luokka ja se on staattinen ainoastaan kokeilumielessä. Ovatko projektin luokat staattisia vai ei, ei näyttisi olevan mitään ihmeellistä eroa tässä projektissa.

Jokainen funktio voisi siis olla globaalinen, mutta luokkamalli on otettu käyttöön lähinnä selkeyden takia. Ilmentymiä voidaan luoda toisten luokkien sisällä ja JavaScript-tiedostoja saatetaan ladata myös tapauskohtaisesti riippuen siitä, millä sivuilla käyttäjä on.

Joissain JavaScript tiedostoista on JSDoc, jonka avulla voi perehtyä yksityiskohtaisemmin tiedoston toimintaan. Tässä kuitenkin vielä listataan tärkeimmät tiedostot ja niiden tarkoitukset.

## common.js
## button.js
## view.js
## session.js
## backend.js

# Testaaminen
# Jatkokehitysideoita