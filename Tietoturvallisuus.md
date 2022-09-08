# Tietoturvan määritelmä

Tietoturvan klassinen määritelmään kuuluu 3 osa-aluetta:
1. Luottameksullisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös

4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiation)

## Luottamuksellisuus
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä.-> lokijärjestelmät ja sähköinen tunnistus eli autentikaatio (authentication)

# Riskienhallinta
Tietoturvallisuuden ylläpito on osa riskien hallintaa. Siihen kuuluu riskien tunnistaminen (etsiminen), niiden vaikutusten arviointi (mitä vaikuttaa, jos vahinko tapahtuu) sekä miten riskeihin reagoidaan (counter measures). 

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit ja potentiaaliset riskit sekä tulevaisuus eli uhkakuvat

## Vaikutusten arvionti
Mitä vahingon tapahtumian aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, taloudellisia menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäköisesti realisoituu esim. 

* Äärimmäisen harvoin 0 pistettä
* Noin viiden vuoden sisällä 1 pistettä
* Vuoden-parin välein 2 pistettä
* Useammin 3 pistettä

![Riskien Evaluointi](https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/docs/Pictures/RiskienEvaluointiTaulukko.png)

Organisaation ylin johto määrittelee huväsyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksyttävä riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimäisen harvinainen
* **Pienenetään** riskiä, tehdään varotoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# RASEKON:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja teitojärjestelmiä. RASEKON:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet- yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori.

![Rasekon Tietojärjestelmät](https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/docs/Pictures/RasekonTietoj%C3%A4rjestelm%C3%A4t.png)

## Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä:
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?"
* "Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind mao), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.