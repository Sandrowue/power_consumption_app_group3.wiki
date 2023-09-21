# Sovelluksen perusarkkitehtuuri

Sovellus koostuu Web-sivustosta, joka näytää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12:00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi**-mikrokontrollerin avulla.

![Sähköhinnan sivusto drawio](https://github.com/Sandrowue/SmartHome/assets/71585959/aa8e056e-ce6c-43fd-b58e-ee9b3335d0b4)

## Web-palvelin
Palvelin toteutetaan Node.js-kirjaston toimintojen avulla. Seuraavassa taulukossa on joitakin linkkejä vanhoihin Node.js-harjoituksiin ja Internetin tietolähteisiin:
 
| Linkki | Sisältö |
|---|---|
https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki | Perustietoja Node-pohjaisen API:n rakentamiseen
https://github.com/MikaVainio/Huoltotietokanta/wiki | Wikisivuilla joitakin hyödyllisliä linkkejä tukisivuihin
https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm | Tuoriaali Express-kirjaston käyttämisestä Node.js-palvelimessa
https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction | Node.js- ja Express-kirjastojen esittely MDN:n sivustolla

## Tietokantapalvelin
Asiakas käyttää ennestään PostgreSQL-palvelinta, joten sovelluksen tietokannaksi tulee PostgreSQL 14.
| Linkki | Sisältö |
|---|---|

## Välityspalvelin
Asiakkaalla on käytössä Linux-pohjainen NGINX-palvelin, joka toimii reverse proxy -tilassa ja välittää varsinaisen web-palvelimen tiedot asiakasohjelmistoille.
| Linkki | Sisältö |
|---|---|

# Asiakasvaatimukset
Asiakas haluaa, että sovelluksella on seuraavat perusominaisuudet:
1. Sovellusta voidaan käyttää erillaisilla laitteilla: Sää- ja sähkön hintatietoja tutkitaan useimmin älypuhelimen näytöllä. Myöhemmin on tarkoitus lanseerata tabletilta käytettävä älykotisovellus. Satunnaisesti sovellusta käytetään myös tietokoneelta. Varsinaisesta kotiautomaatiosta huolehditaan Raspberrry Pi -mikro-ohjaimen avulla.
2. Sovelluksen pitää näyttää sähkön hinta seuraavalle 24 h jaksolle. Tiedot julkaistaan päivittäin klo. 12.00.
3. Sovelluksen pitää näyttää paikkakunnan sääenuuste seuraavalle 5:lle vuorokaudelle.
4. Käyttäjän on voitava määritellä itse sähköhinnan "kipuraja", jonka yli menevien tuntien pitää erottua selkeästi.
5. Sovelluksen pitää kerätä historiatiedot lämpötilasta, tuulesta ja sähkön tuntihinnasta ja niitä pitää voida selata.
6. Sovelluksen kohderyhmään kuuluvat eri ikäiset käyttäjät. Sitä ei ole lähtökohtaisesti suunniteltu diginatiiveille, vaan oletetaan, että käyttävät eivät esim. tunne älylaitteissa käytettäviä eleitä. Niille voidaan rakentaa tuki, mutta sovellusta on voitava käyttää myös pelkkien painikkeiden avulla.

# Resursseja
| Linkki | Sisältö |
|---|---|
https://www.figma.com/ | Figma web-luonnosten ja prototyyppien tekemiseen tarkoitettu työkalu
https://www.pexels.com/fi-fi/ | Kuvapankki
https://pixabay.com/ | Kuvapankki

## Scheduler microservicen kaavakuva
![sheduler drawio](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/9462aea9-4001-4fd9-b89f-ed50a094f0fe)

# Datat valmistelua

Joskus joudutaan muokkaamaan dataa sopivaan muotoon, jotta se voidaan järkevästi tallentaa tietokantaan. Eräs yleisimmistä muodoista on CSV (Comma Separated Values). Ongelmana tässä tiedostomuodossa on eri maissa käytössä olevat desimaalierottimet. Suomessa ja Brasiliassa käytetään desimaalipilkkua, jolloin sarakkeiden välisenä erottimena ei voi käyttää pilkkua `,`, vaan sen tilalla on puolipiste `;`. SQL-kielessä taas käytetään desimaalierottimena pistettä. Tästä syystä joudutaan usen tekemään korvauksia, joiden suorittamiseen Excel tai muu taulukkolaskentasovellus on erinomainen työkalu. Lisäksi saatetaan joutua muokkaamaan päivämäärä- ja kellonaikamuotoja. Suomessa käytetään tuntien, minuuttien ja sekuntien välillä pistettä `.` ja useimmissa muissa maissa kaksoispistettä `:`. Seuraavassa Excel-ohjelmassa tehtyjä muunnoksia:

![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/0c9f3e77-99e8-4da1-8370-16c8c02d9fcc)

Kuvien laskentataulukoissa alkuperäinen päivämäärä on ollut muotoa `2023-09-20 10:30:00` Se on jaettu päivämääräksi ja kellonajaksi **Tiedot**-työkaluryhmän **Teksti sarakkeisiin** -toiminnolla välilyönnin kohdalta. Tässä yhteydessä on tärkeää, että luotavien sarakkeiden tietotyypiksi määritellään teksti, ei yleinen. Tämän jälkeen sarakkeet yhdistetään katenointioperaattorilla `&` aikaleimaksi, jossa on `T` päivän ja kellonajan välissä ja `Z` UTC-ajan tunnisteena. Uusi muoto on `2023-09-20T10:30:00Z`. Desimaalipilkku on vaihdettu desimaalipisteeksi `VAIHDA()`-funktion avulla. Muunnosten jälkeen tiedot on kopioitu ja liitetty arvoina toiseen laskentataulukkoon, joka tallenetaan sarkainerotelluksi tekstitiedostoksi.

> ⚠️ : Useimmissa ohjelmointikielissä merkkijonoja voi katenoida `+`-operaattorilla. Excelissä tämä operaattori on varattu pelkästään numeriseen yhteenlaskuun. '&'-operaattorilla yhdistetään merkkijonoja Excelissä, mutta ohjelmointikielissä se on loogisen JA operaation operaattorimerkki.

