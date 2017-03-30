# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-ja-profiilikuvaukset)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Touchpoint](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](#testauksen-vaatimukset-testing-requirements)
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


## Sidosryhmät ja profiilikuvaukset



[Profiilikuvaukset](https://github.com/Agumonn/Repoma/wiki/Profiilikuvaukset)






## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/Agumonn/Repoma/blob/master/Untitled%20Diagram.jpg?raw=true)

## Asiakaspolku (Customer Journey)



![](https://i.imgur.com/nd1XOHh.png)


## Touchpoint

![](https://github.com/Agumonn/Repoma/blob/master/touchpoint.JPG?raw=true)


## Yleiset käyttötapaukset (General Use Cases)


### USE CASE 1


[USE CASE 1](https://github.com/Agumonn/Repoma/wiki/USE-CASE-1)


![](https://github.com/Agumonn/Repoma/blob/master/USE-CASE-1.jpg)


### USE CASE 2


[USE CASE 2](https://github.com/Agumonn/Repoma/wiki/USE-CASE-2)



![](https://github.com/Agumonn/Repoma/blob/master/USE-CASE-2.jpg)



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
|TV01	|Sovelluksen tulee ilmoittaa toiselle osapuolelle ONT:stä ja siihen liittyvistä kommenteista|
|TV02	|Sovelluksen tulee ilmoittaa jos tarkastus, kommentointi yms ei tapahdu x ajan kuluessa.|
|TV03	|Oppilaan tulee antaa vertaisarvioijan tiedot.|
|TV04	|Oppilaan pitää pystyä muuttamaan vertaisarvioijan tietoja jos jotakin odottamatonta tapahtuu.|
|TV05	|Vanhan version päälle pitää pystyä lataamaan uusin versio/pitää pystyä poistamaan vanha|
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
| PREQ02 | Pitää pystyä tarkastelemaan vanhoja versioita  |



### Tietoturva?


| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| SREQ01 | s-posti linkit eivät saa joutua vääriin käsiin |
| SREQ02 | Yhteyden tulee olla aina salattu/suojattu | 
| SREQ03 | xx | 




## Palvelu MockUp-prototyyppi


[MOCKUP](https://www.fluidui.com/editor/live/livePreview/cF9heFhEZUFVd25hbUIyZm1EdUV0Z3hVRjhaT0gyS1dGTQ==)


## Tärkeimmät tunnistetut ominaisuudet (Features)


[Ominaisuus 1](https://github.com/Agumonn/Repoma/wiki/Ominaisuus-1)


[Ominaisuus 2](https://github.com/Agumonn/Repoma/wiki/Ominaisuus-2)


[Ominaisuus 3](https://github.com/Agumonn/Repoma/wiki/Ominaisuus-3)




## Testauksen vaatimukset (Testing requirements)


### Testattavuus


|ID|Vaatimuksen kuvaus|
|:-:|:-:|
|SK1|[Ruuhkanhallinta](https://github.com/Agumonn/Repoma/wiki/Testi-1)|
|ETV01|[Selaimet](https://github.com/Agumonn/Repoma/wiki/Testi-2)|
|TV01|[Kuittaus](https://github.com/Agumonn/Repoma/wiki/Testi-3)|
|TV04|[Tietojen muuttaminen](https://github.com/Agumonn/Repoma/wiki/Testi-4)|
|TV05|[ONT poisto](https://github.com/Agumonn/Repoma/wiki/Testi-5)|
