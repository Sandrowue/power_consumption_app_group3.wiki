 # Tietokantapalvelimen asennus

Tietokantapalvelimen perusasetukset ilmenevät seuraavasta taulukosta
| Asetus | Arvo |
|---|---|
Asennushakemisto | C:\Program Files\PostreSQL\15
Datahakemisto | C:\Progrm Files\PostreSQL\15\data
Pääkäyttäjätunnus | postres
TCP-portti | 5432
Locale | Finnish - Finland
Operating System Account | NT AUTHORITY\NetworkService
Database Service | postgresql-x64-15
Command Line Tools Installation Directory | C:\Program Files\PostgreSQL\15
pgAdmin4 Installation Directory | C:\Program Files\PostgreSQL\15\pgAdmin 4
Stack Builder Installation Directory | C:\Program Files\PostgreSQL\15
.net-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\Npgsql
JDBC-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\pgJDBC
64 bit ODBC -tietokanta-ajurin hakemisto | C:\Program Files\PostgreSQL\psqlODBC
pgAgent-palvelun Windows-käyttäjätunnus | postgres
PgBouncer-hakemisto | C:\Program Files\PgBouncer
PgBouncer-portti | 6432

## Suojausmuutokset
Windows- palomuuriin luotiin sääntö, joka sallii TCP-liikenteen porttiin 5432. 
Se tallennettiin nimellä PostreSQL sisään tulevan liikenteen sääntöihin (In-bound rules).
![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/7f812931-b7d0-4986-87d4-4afbe10fcf83)


Valitse sisään tulevan liikenteen säännöt (Inbound Rules) ja luo uusi sääntö.
![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/34f8bae6-e7a0-4783-aabf-89d96e3a6fec)


Sääntö kannattaa tehdä portille, jolloin mikä tahansa sovellus voi käyttää tietokantapalvelimen TCP-porttia.
![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/eae7f9a9-bc10-4191-a80d-962bc498c8c0)


Oletusasennuksena tehty palvelin kuuntelee porttia 5432.

Salli yhteydet.

![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/555a8fde-e8e2-441e-939c-e75a06be6cd3)


Määrittele, missä verkoissa yhteys sallitaan: 
- Kun kone on liitetty toimialueeseen
- Yksityisissä verkoissa, kuten työryhmissä, kotona tai työpaikalla
- julkisissa verkoissa. Huomaa, että VMWarea käytettäessä saattaa käydä niin, että toimialueverkko (domain) voi muuttua yksityiseksi verkoksi                           
  (private) koneen sammuttamisen jälkeen. Tästä syystä kannattaa aina rastittaa vaihtoehdot Private ja Public.

![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/463eff9c-fb1a-4e3a-818a-85b275854c12)


Anna säännölle kuvaava nimi ja tarvittaessa kirjoita kuvaus siitä, mitä varten sääntö on luotu.


Paikallisen lähiverkon (192.168.196.x) koneiden liikennöinti sallittiin lisäämällä `pg_hba.conf`-tiedostoon seuraava asetus:
Polku -> Program Files\PostgreSQL\15\data

```shell
# Allow connections from local network
host 	all		all		192.168.196.0/24	scram-sha-256	
```
![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/9777aeb0-2f3b-4173-840d-a8a37f673763)


Vanhemmissa versioissa saataa olla tarpeen myös määritellä palvelin käyttämään kaikkia verkkokortteja. 
Tämä tehdään `postgresql.conf` - tiedostoon: 

![kuva](https://github.com/Sandrowue/power_consumption_app_group3/assets/71585959/1d3e7573-a558-4f3c-ab0a-b6e67705130f)


#-------------------------------
#CONNECTIONS AND AUTHENTIFICATION
#-------------------------------

#-Conection Settings-

listen_addresses = '*'       #what IP address(es) to listen on;

                                     #comma-separated list of addresses;

                                     #defaults to 'localhost'; use '*' for all
 
                                     # (change requires restart)

port = 5432                          # (change requires restart)

max_connections = 100                # (change requires restart)

#superuser_reserved_connections = 3  # (change requires restart)





