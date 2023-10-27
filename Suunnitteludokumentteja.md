# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä jä näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

## Kotisivu
Kotisivulla näkyy sähkön senhetkinen tuntihinta ja myöhemmin myös tiedot lämpötilasta ja tuulesta. Sivun alareunassa on selaimessa suoritettavalla koodilla toimiva kello ja kalenteri.

Kotisivun renderöintiin tarvittavan datan hakemisessa tarvitaan SQL-lause on määritelty tiedostossa `getHomePageData.js`.
Kyselyn SQL-lause on `SELECT price FROM public.current_prices`.

Kodisivun index.handlebars dynaaminen data tuotetaan alla olevan kaavion mukaisesti
ja renderöidään `app.js`-tiedostossa seuraavasti:
![Sähköhinta_sovellus_kotisivu drawio](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/4c893660-2285-41eb-8c7d-98645e66c87b)


## Sähkön hinta tunnettain -sivu
Tämä sivun data saadaan samasta lähteestä ja lähes samalla funktiolla, kun kotisivun data:

Kyselyn tulosjoukkoon otetaan mukaan aikaleima ja luetaan kaikki rivit ja renderöidään ne html-taulukoksi.