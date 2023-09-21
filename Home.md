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
