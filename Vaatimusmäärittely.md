# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus




### Palvelukuvaus
Sähköinen opinnäytetyön arviointityökalu. Korvaa nykyisen paperirumban.


### Vaatimusmäärittelytyön tilaaja

Karo "sahkaman" Saharinen

### Vaatimusmäärittelyn toimittaja

Aku Karttunen K8522

## Asiakastarina

Antti opiskelija on keksinyt aiheen Opinnäytetyötä varten. Otto kirjautuu palveluun ja submittaa idea ehdotuksen koulutusvastaavalle.  Koulutus vastaava joko hylkää(ja vaatii lisäselvityksen) ,hyväksyy aiheen. Antin aihe hyväksytään. Kuukausi myöhemmin Antti on saanut ONT:n valmiiksi ja lataa uusimman version palveluun. Muutama päivä myöhemmin Antin sähköpostiin kilahtaa viesti, jossa on kerrottu korjattavat kohdat. Antti korjaa virheet/puutteet ja palauttaa korjatun version. Antin viimeinen versio hyväksytään. Antti suorittaa vielä itsearvionnin. Muutama viikkoa myöhemmin Antin Sähköposti kilahtaa ja Antin ONT on suoritettu ja arvioitu.


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)



[Profiilikuvaukset](https://github.com/Agumonn/Repoma/wiki/Profiilikuvaukset)






## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/Agumonn/Repoma/blob/master/Untitled%20Diagram.jpg?raw=true)

## Asiakaspolku (Customer Journey)



![](https://i.imgur.com/nd1XOHh.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)




| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)


### USE CASE 1


![](https://github.com/Agumonn/Repoma/blob/master/USE-CASE-1.jpg)


### USE CASE 2


![](https://github.com/Agumonn/Repoma/blob/master/USE-CASE-2.jpg)



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
|TV01	|Sovelluksen tulee ilmoittaa toiselle osapuolelle ONT:stä ja siihen liittyvistä kommenteista|
|TV02	|Sovelluksen tulee ilmoittaa jos tarkastus, kommentointi yms ei tapahdu x ajan kuluessa.|
|TV03	|Oppilaan tulee antaa vertaisarvioijan tiedot.|
|TV04	|Oppilaan pitää pystyä muuttamaan vertaisarvioijan tietoja jos jotakin odottamatonta tapahtuu.|
|TV05	|Vanhan version päälle pitää pystyä lataamaan uusin versio|
|TV06	|Koulutusvastaavan pitää pystyä tarkastelemaan/muokkaamaan arvioijien tietoja.|
|TV07	|Opinnäytetyö pitää olla luettavissa verkossa|
|TV08	|Koulutusvastaavan pitää pystyä kommentoimaan verkossa luettavaa versiota|
|TV09	|Koulutusvastaavan hyväksymä version pitää lähettää arvionti linkki arvostelijoille (opiskelija,vertainen,Ohjaajat ja koulutusvastaava|
|TV10| Palveluun kirjaudutaan JAMK tunnuksilla|

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
|ETV01	|Sovelluksen pitää toimia kaikilla selaimilla.|
|ETV02	|Sovelluksen tulee toimia myös muualla kuin vain JAMKin verkossa.|
|ETV03	|Sovelluksen pitää päästä JAMKin tietokantaan.|
|ETV04	|Sovelluksen tulee ilmoittaa sähköpostilla työhön liittyvistä muutoksista.|
|ETV05|Järjestelmän pitää ilmoittaa muokatuista tiedoista osapuolille joille se kuuluu|

### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| PREQ01 | Pitää pystyä kirjautumaan aina | 
| PREQ02 | Pitää pystyä latamaan isoja tiedostoja ~50mt |


### Luotettavuus?



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| RREQ01 | Pitää pystyä tarkastelemaan vanhoja versioita --> eivät saa kadota palvelusta | 
| RREQ02 | xx | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| SREQ01 | s-posti linkit eivät saa joutua vääriin käsiin |
| SREQ02 | Yhteyden tulee olla aina salattu/suojattu | 
| SREQ03 | xx | 


### Käytettävyys



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| UREQ01 | Vaatimus? | 
| UREQ02 | Vaatimus? |  



## Palvelu MockUp-prototyyppi

[MOCKUP](https://www.fluidui.com/editor/live/livePreview/cF9heFhEZUFVd25hbUIyZm1EdUV0Z3hVRjhaT0gyS1dGTQ==)

## Tärkeimmät tunnistetut ominaisuudet (Features)
[Ominaisuus 1](https://github.com/Agumonn/Repoma/wiki/Vaatimusmäärittely/ominaisuus1)
[Ominaisuus 2](https://github.com/Agumonn/Repoma/wiki/Vaatimusmäärittely/ominaisuus2)
[Ominaisuus 3](https://github.com/Agumonn/Repoma/wiki/Vaatimusmäärittely/ominaisuus3)





## Julkaisun suunnitelma


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

# Testauksen vaatimukset (Testing requirements)

### Testattavuus



# Tunnistetut riskit ja testikohteet


### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


