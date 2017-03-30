# Testitapaus ID : TCID1234

Testitapauksen suunnittelija: Karttunen Aku

Testitapauksen hyväksyjä: xx

Luontipvm : 30.03.2017

## Päivityshistoria

versio 0.1 - 30.03.2017 Karttunen Aku - Testitapaus luotu

## Testitapauksen kuvaus

Testataan ruuhkanhallintaa. Kuinka monta yhtäaikaista kirjautumista järjestelmä sietää.

## Lähde testille

Testauksen tarve tulee siitä että palvelulla voi olla monta yhtäaikaista käyttäjää.

### Ruuhkanhallinta

#### Alkutilanne (Pre-state): Kukaan ei ole kirjautunut sisään.

Palvelun tulee olla pystyssä, mutta irti julkisesta liikenteestä.

#### Testiaskeleet (Test Steps)

#### Askel ja odotettu tulos

Laitetaan bottiarmeija kirjautumaan palveluun yhtäaikaisesti ja odotetaan niiden kykenevän kirjautumaan.
Huomioitava testin aikana

### Kuinka moni kirjautuminen epäonnistuu?

#### Testin lopputilanne (End-State)

Palveluun on kirjautunut sisään x määrä "käyttäjiä"

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: 95% kirjautumisista onnistuu.
FAIL: Liian moni kirjautuminen epäonnistuu ruuhkan takia.