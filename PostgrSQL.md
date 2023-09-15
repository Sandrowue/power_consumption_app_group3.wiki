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

Paikallisen lähiverkon (192.168.196.x) koneiden liikennöinti sallittiin lisäämällä `pg_hba.conf`-tiedostoon seuraava asetus:

```shell
# Allow connections from local network
host 	all		all		192.168.196.0/24	scram-sha-256	
```



