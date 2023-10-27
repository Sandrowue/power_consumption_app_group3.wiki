# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä jä näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

## Kotisivu
Kotisivulla näkyy sähkön senhetkinen tuntihinta ja myöhemmin myös tiedot lämpötilasta ja tuulesta. Sivun alareunassa on selaimessa suoritettavalla koodilla toimiva kello ja kalenteri.

Kotisivun renderöintiin tarvittavan datan hakemisessa tarvitaan SQL-lause on määritelty tiedostossa `getHomePageData.js`.
Kyselyn SQL-lause on `SELECT price FROM public.current_prices`.

Kodisivun index.handlebars dynaaminen data tuotetaan alla olevan kaavion mukaisesti
ja renderöidään `app.js`-tiedostossa seuraavasti:
![Sähköhinta_sovellus_tuntihinta drawio](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/d45edff0-62f1-44e9-bda7-de3382665910)



## Sähkön hinta tunnettain -sivu
Sivulla on taulukko ja pylväskaavio, jossa näkyvät seuraavien tuntien sähkön hinnat.

Tämä sivun data saadaan näkymästä `hourly_page`. Näkymän kaikki rivit luetaan moduulin `getHourlyPageData.js` funktiolla `getHourlyPrice`.
![Sähköhinta_sovellus_tuntihinta drawio](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/9b550bfc-8cce-4c06-9663-ca4268bc54e3)

