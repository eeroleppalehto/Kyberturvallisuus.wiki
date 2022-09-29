# SQL server
Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää Microsoft SQL Server Standard 2019 tietokanatamoottoria.

```
Asennus hakemisto:
`C:\Program Files\Microsoft SQL Server\`


MSSQLSERVER
`.\MSSQL15.MSSQLSEVER`

Järjestelmätietokannat:
`C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data`

Tavalliset tietokannat:
`C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data`

Tapahtumaloki:
`C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data`

Varmuuskopiot:
`C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup`



Analysis service
Datahakemisto: `C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data`
Lokihakemisto: `C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log`
Väliaikaishakemisto: `C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp`
Varmuuskopiot: `C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup`

Asennuksen iniliasaatiotieodosto: 
`C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112530\ConfigurationFile.ini`
```

Täydellinen konfirugaatio [tästä](https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/SQLServerConfiguration.txt) linkistä.

## SQL Server palvelutilit
Tietokantapalvelimien keskitettyä hallintaa varte luotiin seuraavat tunnukset:

| Name | Type | Description |
|---|---|---|
DBAgent | User | Hallinta-agentti
DBAnalysis | User | SQL Server Analysis Service
DBIntegration | User | SQL Intgration Service (SIS)
DBServer | User | SQL Server database engine

Kaikien palvelutunnusten salasana on `Q2werty`.

Palvelutunnukset voidaan luoda käyttämällä [ tästä linkkiä](https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/Palvelutilit.txt)

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehtysääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`

| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SQL Server | | Domain | Yes |    Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any |

Palomuurisäännön asetukset löytyvät [tästä](https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/Palomuuriasetus.csv)

## SQL Server protokollat
Palvelimella käytössä seuraavat protokollat:

| Protocol Name | Status |
| --- | --- |
Shared Memory | Enabled
Named Pipes | Enabled
TCP/IP | Enabled

Management Studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia:

| Name | Order | Enabled |
| --- | --- | --- |
Shared Memory | 1 | Enabled
TCP/IP | 2 | Enabled
Named Pipes | 3 | Enabled
