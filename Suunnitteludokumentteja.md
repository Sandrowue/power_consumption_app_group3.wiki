# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä jä näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

## Kotisivu
Kotisivulla näkyy sähkön senhetkinen tuntihinta ja myöhemmin myös tiedot lämpötilasta ja tuulesta. Sivun alareunassa on selaimessa suoritettavalla koodilla toimiva kello ja kalenteri.

Kodisivun index.handlebars dynaaminen data tuotetaan alla olevan kaavion mukaisesti:

## Sähkön hinta tunnettain -sivu
Tämä sivun data saadaan samasta lähteestä ja lähes samalla funktiolla, kun kotisivun data:

Kyselyn tulosjoukkoon otetaan mukaan aikaleima ja luetaan kaikki rivit ja renderöidään ne html-taulukoksi.