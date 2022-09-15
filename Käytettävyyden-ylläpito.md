# Käytettävyyden ylläpito

[github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/wiki/Käytettävyyden-ylläpito](github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/wiki/Käytettävyyden-ylläpito)

## Varmuuskopiot
Varmuuskopioinnin suunittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopioitistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi


Palauttaminen:

**Differentiaalivarmistusstrategiassa** palautetaan ensin täys varmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentiaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistus ollaan ottamassa.

**Inkrementiaalivarmistuksesssa** palautetaan ensin täysvarmistus ja kaikki inkrementiaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementiaalivarmistuksen vaatima aika pysyyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redundant Array of Inexpensive Disks)
[Standard_RAID_levels](https://en.wikipedia.org/wiki/Standard_RAID_levels)