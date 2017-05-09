# ID:den muuttaminen UUID:ksi

Oppimisen seurannan oikeanlaisen toiminnan edellytyksenä on, että kaikkien tehtävien `div`-elementtien ID-arvot ovat uniikkeja. Internetistä löytyy useita UUID:tä generoivia sivustoja, kuten esim. [uuidgenerator.net](https://www.uuidgenerator.net). Mikäli kuitenkin halutaan vaihtaa useampi ID kerrallaan, esim. koko kurssimateriaalin IDt, on järkevämpää käyttää skriptiä.

Ohtukisällin juurikansiosta löytyvässä `_id-scripts` -kansiossa on kaksi Ruby-skriptiä, `check_IDs.rb` sekä `change_ID_to_UUID.rb`. Skriptien käyttö vaatii Ruby-ympäristön asentamisen, johon löytyy ohjeet esim. [Ruby-sivustolta](https://www.ruby-lang.org/en/documentation/installation/).

#### Skriptien selitys
* `check_IDs.rb` tarkistaa, ettei HTML-tiedostoissa ole ennestään duplikaatti-ID:tä. Skripti ilmoittaa mahdollisista duplikaatti-ID:stä, sekä niiden sijainneista. Kaikki duplikaatti-IDt on selvitettävä ennen ID:den vaihtamista.
* `change_ID_to_UUID.rb` käy rekursiivisesti läpi kansiossa sijaitsevat HTML-tiedostot ja vaihtaa niiden tehtäväelementtien ID:t UUID:ksi.

### Esim. MAA5-kurssimateriaalin ID:den vaihto

Luodaan uusi kansio, minne sijoitetaan tiedostot `check_IDs.rb`, `change_ID_to_UUID.rb`, sekä `maa5`-kansio jonka sisällä kurssimateriaalin HTML-tiedostot ovat. Kansiorakenteen pitäisi olla suurin piirtein tämännäköinen:

```bash
├── change_ID_to_UUID.rb
├── check_IDs.rb
├── maa5
│   ├── index.html
│   ├── jne...
```

Avataan komentorivi hakemiston kohdalla.

Suoritetaan ensin `check_IDs.rb` komennolla `ruby check_IDs.rb`

```bash
❯ ruby check_IDs.rb
Duplikaatti-ID löydetty tiedostossa:
'firstEx' tiedostossa 'maa5/luku0/index.html'

Valmis!
```
`check_IDs.rb`-skripti ilmoittaa, että kurssimateriaalissa on tällä hetkellä yksi duplikaatti-ID, `firstEx` tiedostossa `maa5/luku0/index.html`. Tämä on korjattava ennen kuin `change_ID_to_UUID.rb`-skripti ajetaan.

Kun duplikaatti-IDt on vaihdettu, ajetaan skripti uudestaan.

```bash
❯ ruby check_IDs.rb
Valmis!
```

Skripti ei löytänyt enää duplikaatteja, eli kaikki IDt voidaan vaihtaa.

>	HUOM! `change_ID_to_UUID.rb`-skriptin ajaminen muuttaa peruuttamattomasti HTML-tiedostojen ID-arvoja. Suorita skripti aina varmuuskopioidulla kurssimateriaalilla.

Suoritetaan `change_ID_to_UUID.rb` komennolla `ruby change_ID_to_UUID.rb`

```bash
❯ ruby change_ID_to_UUID.rb
Valmis!
```

HTML-tiedostojen tehtävä-elementtien ID-arvot on nyt vaihdettu UUID:ksi.