# Kisallioppiminen.fi kehitysohjeet

Kokoelma sääntöjä ym. ohjeita kisallioppiminen.fi ylläpitoon ja kehittämiseen.

## Kurssimateriaalin muotoilut

### Button.js toiminnan vaatimukset

### Tavoite checkboxien toiminnan vaatimukset

---

### Uuden kurssin lisääminen lomakkeeseen

Uusia kursseja voi lisätä "Uusi kurssi" -lomakkeeseen muokkaamalla `omat/kurssihallinta.html` dropdown-menua (id on `courseSelect`).

```html
<div class="col-md-6">
  <select id="courseSelect" name="courseSelect" class="form-control">
    <option value="may1">MAY1</option>
    <option value="maa2">MAA2</option>
    <option value="maa3">MAA3</option>
    <option value="maa4">MAA4</option>
    <option value="maa5">MAA5</option>
  </select>
</div>
```
**Esimerkki**

MAA6 -kurssin lisääminen onnistuu lisäämällä uusi `<option>`-elementti listaan.
```html
<div class="col-md-6">
  <select id="courseSelect" name="courseSelect" class="form-control">
    <option value="may1">MAY1</option>
    <option value="maa2">MAA2</option>
    <option value="maa3">MAA3</option>
    <option value="maa4">MAA4</option>
    <option value="maa5">MAA5</option>
    <option value="maa6">MAA6</option>
  </select>
</div>
```

**Riippuvuudet**
* Uusien kurssien luominen
---

### Ei kommentoituja tehtäviä kurssimateriaaliin

Kommenttien sisällä olevia tehtäviä `<!-- -->` ei tule lisätä kurssimateriaaliin.

**Esimerkki**
```html
<!--
  <div class="tehtava">
    ...
  </div>
-->
```

**Riippuvuudet**
* Tulostaulun näkyminen oikein ja tehtävien oikea numerointi

---

### Tehtävät/teoriat omiin elementteihin
Tehtävät ja teoriaosuudet tulee jakaa oikein nimettyjen `<div>` elementtien sisään.

**Esimerkit**
* Teoriaosuudet: `div class="teoria"`
* Tehtävät: `div class="tehtava"`

**Riippuvuudet**
* Näytä/piilota painikkeet

---

_Malli_
### Otsikko
Sanallinen kuvaus

**Esimerkit**
* Lisätietoa
* Koodin pätkää

**Riippuvuudet**
* Toiminnallisuus, joka tarvitsee tätä sääntöä
* Tiedosto joka liittyy tähän tapaukseen