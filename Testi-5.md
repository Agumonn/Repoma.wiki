# Testitapaus ID : TCID1236

Testitapauksen suunnittelija: Karttunen Aku

Testitapauksen hyväksyjä: xx

Luontipvm : 30.03.2017

## Päivityshistoria

versio 0.1 - 30.03.2017 - Karttunen Aku - testitapaus luotu

## Testitapauksen kuvaus

Oppilas poistaa opinnäytetyönsä palvelusta. Onnistuuko?

## Lähde testille

Joissain tapauksissa oppilas ehkä haluaakin aloittaa hommansa alusta tjsp. Tässä tilanteessa vanha työ pitää saada pois järjestelmästä.

Oppilaan pitää pystyä poistamaan opinnäytetyönsä palvelusta.

## Alkutilanne (Pre-state):

Oppilaalla tulee olla opinnäytetyö ladattuna palveluun.

##Testiaskeleet (Test Steps)

Askel ja odotettu tulos

Kirjaudutaan sisään.

Poistetaan opinnäytetyö ja työ poistuu.

Ladataan uusi opinnäytetyö. Järjestelmä näyttää uuden työn eikä vanhaa.

## Huomioitava testin aikana

Ei ihmeempiä.

## Testin lopputilanne (End-State)

Vanha opinnäytetyö on poistettu ja uusi on luettavissa/arvioitavissa.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Vanha opinnäytetyö poistuu ja tilalle saadaan uusi.
FAIL: Vanha opinnäytetyö näkyvissä vaikka uusi ladattu/uusi ei näy ollenkaan.