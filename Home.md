# Hallinta ja suojautuminen

## Virtuaaliympäristö
Käynnistystiedosto luodaan komennolla `COPY CON AUTOEXEC.BAT`

Käyttajien lisääminen CSV-tiedostosta tehdään seuraavasti:

```powershell
$credentials = Get-Credentials
$File = "C:\Users\EL\Documents\Käyttäjät.csv"
New-Aduser
```