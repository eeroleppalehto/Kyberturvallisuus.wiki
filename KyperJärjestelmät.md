Kyberturva 17.11.2022 Tehtäviä

Mitä tarkoittaa kryptojärjestelmä? Millaisista erilaisista algoritmeista kryptojärjestelmä koostuu? Mikä on kunkin algoritmin tehtävä kryptosysteemissä? (engl. cryptosystem)
	-Kryptojärjestelmä on joukko algoritmeja jotka muuttaa tekstin


Millaisia erilaisia kryptojärjestelmiä historian saatossa on ollut? Mitä samaa ja mitä eriä niissä on? Mitä eroa on esimerkiksi symmetrisessä ja epäsymmetrisessä salauksessa?
	-Symmetrisessä salauksessa molemmat päät tietävät avausavaimen, kun taas 	epäsym. salauksessa käytetään julkisen/ykstyisen salauksen menetelmää. 

Mihin perustuu väite, että jokin kryprosysteemi on turvallinen tai turvaton?
	- kuinka helppo se on murtaa

	KOODAUSTEHTÄVÄ:
Caesar-salaus (tai yleisemmin shift cipher) on historiallinen, yksinkertainen salaus, jossa selkokielisen viestin salaamiseen ja salatun viestin purkamiseen käytetään yhtä ja samaa avainta (Onko kyse symmetrisestä vai asymmetrisestä kryptojärjestelmästä?). Selkokielisessä viestissä esiintyvää jokaista merkkiä siirretään aina aakkostossa saman verran eteenpäin. Siirron määrä (eli montako aakkosta eteenpäin siirrytään) on salausavain. Jos salausavain on esimerkiksi 13, niin silloin esimerkiksi merkki A siirtyy aakkostossa eteenpäin kirjaimeen N, B kirjaimeen O, C kirjaimeen P ja niin edelleen. Tämä salaus tunnetaan myös nimellä rot13.

Kirjoita jollakin tuntemallasi ohjelmointikielellä toteutus Caesar-kryptojärjestelmälle (siis toteutus salaus- ja purkualgoritmille annetuilla plaintext/ciphertext -syötteillä), jolla pystytään salaamaan käyttäjältä tullut selkokielinen viesti (voi olla tekstitiedostosta luettu tai ihan yksinkertaisesti käyttäjän syöttämä teksti) rot13-salauksella.

Mitä tarkoittaa yksisuuntainen funktio ja miten se toimii? Miksi ja mihin yksisuuntaisia funktioita käytetään?

	Yksisuuntaisella funktiolla tarkoitetaan funktiota, joka helppo suorittaa, mutta sen 	käänteisfunktiolla laskeminen on erittäin työläistä.  
Millaisia erilaisia hyökkäyksiä kryptosysteemejä kohtaan voidaan koittaa tehdä? Mitä tarkoittaa esimerkiksi seuraavat hyökkäystyypit ovat? Mitä ja mihin niitä käytetään? (crypto-it.net/eng/attacks ja https://www.opensourceforu.com/2013/05/cyber-attacks-explained-cryptographic-attacks/ )
known-plaintext attack
		Menetelmä, jossa molemmat plain- ja ciphertext tiedetään joita sen jälkeen 		käytetään selvittämään mui
chosen-plaintext attack
		Heitetään satunnaisia tekstejä saadakseen niiden cipher versiot ja näin 			lähteä selvittämään salausavainta.
ciphertext-only attack
		Hyökkääjällä on vain kyky päästä käsiksi ciphertekstiin. Plaintekstistä on vain 		vaillinaisia tietoja kuten tekstin kieli.
chosen-key attack
		
Brute force
DoS/DDoS
man-in-the-middle
attack on two-time pad
		Mikäli salauksessa on käytetty samaa salasanaa enemmän kuin kerran, 			'attack on two-time pad'- hyökkäyksellä koodauksen purku muuttuu paljon 		helpommaksi
KRACK attack
		Toistohyökkäys WiFi-verkkoihin, jolla hyökkääjä lähettää aikaisemmin 			nappaamansa salasanan tai hashin saaden oikeudet WiFi-verkkoon
Frequency analysis
		Frekvenssi-analyysillä tutkitaan cipher tekstissä esiintyvien kirjainten tai 		kirjain yhdistelmien esiintyvyyttä ko tekstissä. Kun tiedetään kuinka usein eri 		kirjaimet esiintyvät eri kielissä pystytään selvittämään salausavain .
Meet-in-the-middle attack
		Hyökkäys, jolla 
Replay attack
Homograph attack
Dictionary attack






KOODAUSTEHTÄVÄ JATKUU: 
Kirjoita nyt Caesar-salaukselle avaimenluontialgoritmi: eli joka kerta, kun aiotaan salata jotain, KeyGen-algoritmi valitsee satunnaisesti minkä tahansa kokonaislukuarvon väliltä 0…25 (0 tarkoittaa, ettei aakkosto siirry, 25 tarkoittaa, että aakkosto on siirtynyt yhtä vaille täyden kierroksen, eli AàZ, BàA, CàB, …)
Kokeile erilaisia hyökkäystyyppejä murtaaksesi Caesar-salauksen. Mikä oli nopein hyökkäystyyppi?
Onko Caesar-tyyppinen salaus mielestäsi turvallinen vaihtoehto viestien salaamiseksi? Miksi on/ ei ole?


Aiemmin olette työskennelleet ilmeisesti Kleopatra-ohjelmistolla, jolla voi esimerkiksi luoda tiivisteitä, salata tunnetuilla moderneilla salaustekniikoilla viestejä jne. Tutustuitte mitä ilmeisimmin myös tekniikkaan, jolla salasanoja ylläpidetään jossakin tietyssä palvelussa (hash table). Kun johonkin verkkopalveluun tehdään hyökkäys, osana hyökkäyksen tarkoitusta on tehdä tietomurto ja viedä järjestelmästä mahdollisimman paljon arvokasta tietoa.

Joskus muinoin käyttäjien salasanat ja pankkitiedot saattoivat olla salaamattomina palvelimella. Hyökkääjän ei tarvinnut nähdä enää tiedot saatuaan mitään vaivaa salasanojen tai pankkikorttitietojen selvittämiseksi, sillä tieto oli selvätekstinä. Tänä päivänä hyökkääjät joutuvat uurastamaan pikkuisen enemmän, sillä salasanat tosiaan ovat tiivisteinä. Tiivistefunktiot ovat yksisuuntaisia, jolloin niiden algoritmisesta murtamisesta on tehty hankalaa.

Myös tiivisteitä voidaan yrittää murtaa muullakin kuin brute-force tekniikalla.

Selvitä, millaisia hyökkäyksiä ovat
Dictionary attack eli sanakirjahyökkäys
Pass-the-hash
Rainbow-table attack
Birthday attack

Millaisia vastatoimenpiteitä pitäisi tehdä, jotta em. hyökkäystyypit olisivat epämukavia (ei voi sanoa mahdottomia!) hyökkääjälle?
Alla muutamia lähteitä, joista voi tietoa etsiä:
https://www.crowdstrike.com/cybersecurity-101/pass-the-hash/
https://youtu.be/--tnZMuoK3E (Hashing, Salts and Peppers)
https://www.geeksforgeeks.org/understanding-rainbow-table-attack/ 
https://www.cbtnuggets.com/blog/certifications/security/6-cryptographic-attacks-you-should-know 

Onko salasana turvallinen? Mikä tekee siitä turvallisen? Mikä turvattoman? Millä tavalla käyttäjää kannattaa opastaa luomaan oma salasanansa? Millaisia riskejä turvallisen salasanan generoinnissa kuitenkin on?
https://www.security.org/how-secure-is-my-password/ 

Rainbow-table attack käytännössä
Verkossa on paljon esimerkkejä ja materiaalia, miten rainbow-table hyökkäyksen pystyy toteuttamaan. Voidaan tutustua ja kokeilla itse sellaisen tekemistä (jos aikaa on ja löydetään hyvä tutoriaali siihen).
