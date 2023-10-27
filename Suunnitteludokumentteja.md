# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä jä näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

## Kotisivu
Kotisivulla näkyy sähkön senhetkinen tuntihinta ja myöhemmin myös tiedot lämpötilasta ja tuulesta. Sivun alareunassa on selaimessa suoritettavalla koodilla toimiva kello ja kalenteri.

Kotisivun renderöintiin tarvittavan datan hakemisessa tarvitaan SQL-lause on määritelty tiedostossa `getHomePageData.js`.
Kyselyn SQL-lause on `SELECT price FROM public.current_prices`.

Kodisivun index.handlebars dynaaminen data tuotetaan alla olevan kaavion mukaisesti
ja renderöidään `app.js`-tiedostossa seuraavasti:
![Sähköhinta_sovellus_kotisivu drawio](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/be9f53d2-23e8-425e-8456-689944742f9b)




## Sähkön hinta tunnettain -sivu
Sivulla on taulukko ja pylväskaavio, jossa näkyvät seuraavien tuntien sähkön hinnat.

Tämä sivun data saadaan näkymästä `hourly_page`. Näkymän kaikki rivit luetaan moduulin `getHourlyPageData.js` funktiolla `getHourlyPrice`.
![Sähköhinta_sovellus_tuntihinta drawio](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/ffc93095-6ed6-4f9d-9104-b0521e5ce21e)




