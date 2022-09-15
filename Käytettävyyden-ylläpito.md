# Käytettävyyden ylläpito

[github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/wiki/Käytettävyyden-ylläpito](github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/wiki/Käytettävyyden-ylläpito)

## Varmuuskopiot
Varmuuskopioinnin suunittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopioitistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi
