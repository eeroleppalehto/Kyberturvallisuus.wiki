# Hallinta ja suojautuminen

## Virtuaaliympäristö
Käynnistystiedosto luodaan komennolla `COPY CON AUTOEXEC.BAT`

Käyttajien lisääminen CSV-tiedostosta tehdään seuraavasti:

```powershell
$credentials = Get-Credentials
$File = "C:\Users\EL\Documents\Käyttäjät.csv"
New-Aduser
```

| Asetus | Arvo |
|---|---|
Asennushakemisto | C:\ProgramFiles\HuuhaaSofta
Käyttäjätunnus | MattiMeikäläinen
Salasana | Q2werty

## Ohjelmistot
Koneeseen on asennettu seuraavat sovellukset:
* ShareX [lataus linkki](https://github.com/ShareX/ShareX/releases/tag/v14.1.0)