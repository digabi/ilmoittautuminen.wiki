# Ilmoittautumistiedot

Lukio tallentaa ilmoittautumistiedot JSON-muodossa [tutkintopalvelussa](https://koe.ylioppilastutkinto.fi). Ilmoittautumistiedoston määrittely:

* Tutkintokerta on aina muotoa \<vuosi\>\<vuodenaika\>. Vuodeneaika on joko `K` (kevät) tai `S` (syksy), esim. 2015K.
* Jos kokelaalla ei ole suomalaista henkilötunnusta, `hetu`-kenttään laitetaan syntymäaika. YTL antaa kokelaalle kirjoituksia varten korvikehetun, joka on muotoa \<syntymäaika\>-U\<3 numeroa\>, esim. 010199-U103.
* Jos kokelaalla ei ole suomalaista hetua ja hän on jo osallistunut johonkin ylioppilaskokeeseen, niin hänen tulee käyttää YTL:ltä aiemmin saatua korvikehetua. Jos korvikehetu ei ole tiedossa, sitä voi kysyä YTL:ltä.
* Mikäli kokelaan tiedot löytyvät Väestötietojärjestelmästä ylikirjoitetaan kenttien `etunimet` ja `sukunimi` arvot.
* Oppijanumero on OPH:n antama oppijanumero, jonka muoto on 1.2.246.562.24.[0-9]{11}. Jos kokelaalla ei ole oppijanumeroa niin kentän arvo on null.
* Koulutustyypiksi valitaan kokelaan koulutustausta tai tuntematon jos se ei ole tiedossa. Ylioppilastutkintoa suorittavalla kokelaalla täytyy kuitenkin aina olla tunnettu koulutus määriteltynä.
* Jos henkilö uudelleenaloittaa tutkintoaan, niin uudelleenaloittaessa asetetaan `uudelleenaloittaja` kenttään arvo `true`. Kun tutkinto on jo uudelleenaloitettu asetetaan `uudelleenaloittaja`-kenttään arvo `false`.
* Oppilaitos antaa jokaiselle kokelaalleen kokelasnumeron tutkintokertaa varten. Kokelasnumerot ovat numeroita 1:stä 999:n. Oppilaitos ei voi vaihtaa kokelaan kokelasnumeroa sen antamisen jälkeen.
* `äidinkielenKoe` on kokelaan valitseman pakollisen äidinkielen ja kirjallisuuden kokeen tiedot tai `null` jos kokelas ei tällä tutkintokerralla ilmoittaudu äidinkielen ja kirjallisuuden kokeeseen. Kokeen tiedot sisältävät  kokeen koodin (esim. `"A"`, `"A5"`, `"O"`, `"Z"`) sekä tiedon siitä, minkätyyppiseen kokeeseen kokelas osallistuu. 
* `pakollisetKokeet` ja `ylimääräisetKokeet` ovat listoja niistä kokeista, joihin kokelas tällä tutkintokerralla osallistuu sekä tieto siitä, minkätyyppiseen kokeeseen kokelas osallistuu (kts. yllä).
* Suoritetut kurssit, niiden tasot ja kurssimäärät tulee siirtää jokaisen ilmoittautumisen yhteydessä. Erillistä kurssisiirtoa, jota tehtiin ennen vuotta 2017, ei enää tehdä. Kursseista täytyy siirtää ne, jotka ovat samoja aineita kuin mihin kokelas ilmoittautuu; kaikkien suoritettujen tasojen kurssit täytyy siirtää. Esim. Jos kokelas ilmoittautuu lyhyen matematiikan kokeeseen täytyy siirtää pitkän ja lyhyen matematiiken suoritetut kurssit. **Kentän käyttö on päättynyt.**

## Muutokset ilmoittautumistietoihin kevään 2022 tutkinnosta lähtien

Lainsäädännön muutokset aiheuttavat muutoksia ylioppilastutkinnon ilmoittautumistietoihin keväälle 2022. Lukiot voivat tuoda kevään 2022 ilmoittautumistietonsa Ylioppilastutkintolautakunnalle (YTL) 2.12.2021 alkaen. Tällöin tietojen pitää noudattaa muutettua ilmoittautumisskeemaa:

Muutokset lyhyesti:
1. Keväällä 2022 (tai sen jälkeen) ylioppilastutkinnon aloittavat kokelaat eivät enää valitse pakollisia ja ylimääräisiä kokeita. 
2. Syksyllä 2021 (tai sen jälkeen) lukion aloittaneilla on mahdollisuus suorittaa ylioppilastutkinto maksuttomasti viiden ensimmäisen kokeen osalta (ei vaikuta syksyn 2021 ilmoittautumistietoihin).
3. suoritetutKurssit kenttä poistuu käytöstä mutta skeema sallii sen käytön

### Keitä muutos koskee

Muutos koskee kokelaita, jotka aloittavat tutkinnon suorittamisen keväällä 2022 tai sen jälkeen. Heidän ilmoittautumistietojaan tulee ilmoittaa tutkintokertaan `kokelaat` listan tietueessa sijaitsevalla `kokeet` listalla. 

Kokelaat, jotka ovat aloittaneet tutkinnon suorittamisen ennen kevättä 2022, ilmoitetaan `kokelaat` listan tietueessa sijaitsevilla `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kentillä. 

`kokelas` listan yhdessä tietueessa saa olla vain joko `kokeet` -lista tai `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` -kentät.

[Lue lisää muutoksista](https://www.ylioppilastutkinto.fi/ylioppilastutkinto/k2022-tutkintouudistus)

### Uusi `kokeet` lista 
`kokeet` lista sijaitsee ilmoittaumisskeeman `kokelaat` listan tietueessa. `kokeet` listan tietueessa on kaksi kenttää. 

* `koodi` kenttään laitetaan sen kokeen koekoodi, johon kokelas ilmoittautuu. 
* `maksuton` kenttä sisältää tiedon onko kokelas valinnut kyseisen kokeen maksuttomaksi. 

#### Esimerkki

```
 "kokeet": [
   { "koodi": "EA", "maksuton": false },
   { "koodi": "SC", maksuton: false }
 ]
```

### Maksuttomuus 

Maksuton koesuoritus on mahdollinen syksyllä 2021 lukion aloittaneille, jotka kuuluvat uuden oppivelvollisuuslainsäädännön piiriin. Jos kokelas kuuluu syksyllä 2021 lukion aloittaneisiin, hänelle tulee valita viisi ensimmäistä koetta uusintoineen maksuttomaksi asettamalla `maksuton` tietue arvoon `true`. Kokelaille, jotka ovat aloittaneet ennen syksyä 2021, kaikki kokeet ovat maksullisia ja kenttä tulee asettaa `false` arvoon.

Viisi maksutonta koetta voi jakautua useamman tukintokerran yli. Jos kokelas on maksuttomuuden piirissä ja hänellä on viisi koetta tai vähemmän, tulee kaikkien kokeiden `maksuton` tietueen arvon olla `true`. Jos kokelas on aiemmin ilmoittautunut viiteen kokeeseen, tulee `maksuton` tietueen arvon olla  `false`. Tutkintokertana jolloin hänen kokeidensa lukumäärä ylittää viisi, hänen tulee valita mitkä tutkintokerran kokeet ovat maksuttomia. Saman aineen eri oppimäärien kokeet lasketaan tässä yhteydessä eri kokeiksi. Aiemmin maksuttomasti suoritetun hylätyn kokeen uusiminen on edelleen maksutonta, jolloin tietueen arvoksi asetetaan `true`, mutta hyväksytyn kokeen uusiminen on aina maksullista, jolloin tietueen arvon tulee olla `false`. 

Niiden harvalukuisten kokelaiden kohdalla, jotka ovat maksuttomuuden piirissä ja aloittavat tutkinnon syksyllä 2021, YTL hoitaa maksuihin liittyvät asiat erikseen yhdessä lukion kanssa. Nämä kokelaat ilmoittautuvat vanhalla skeemalla, josta puuttuu `maksuton` kenttä. 

### Korottaja-täydentäjät ja erilliskokeen suorittajat

Korottaja-täydentäjät (eli kokelaat, jotka suorittavat kokeita ylioppilastutkinnon valmistumisen jälkeen) ja erilliskokeen suorittajat voivat ilmoittautua toistaiseksi vielä molemmilla tavoilla, joko `kokeet` listalla tai `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kentillä. 

Korottaja-täydentäjät ja erilliskokeiden suorittajien ilmoittautuminen suositellaan kuitenkin tehtävän uudella `kokeet` listalla, koska `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kenttien tuki poistuu, kun kokelaat, jotka ovat aloittaneet ennen kevättä 2022, ovat kaikki valmistuneet tai epäonnistuneet tutkinnossa. Näin ollen järjestelmään ei tarvita tässä vaiheessa enää tehdä muutoksia.

### suoritetutKurssit

Syksyllä 2021 lukion aloittavat eivät enää suorita kursseja, vaan moduleita ja opintojaksoja, joten `suoritetutKurssit` kenttä poistuu käytöstä. Järjestelmä sallii sen mukanaolon ilmoittautumistiedoissa taaksepäin yhteensopivuuden vuoksi, mutta sitä ei käytetä mihinkään YTL:n päässä. 

## Esimerkki

Esimerkki ilmoittautumis-json, jossa ensimmäinen kokelas aloittaa tutkinnon suorittamisen keväällä 2022 ja toinen kokelas on aloittanut sen jo aiemmin.

```
{
  "tutkintokerta": "2022K",
  "koulunumero": 1234,
  "kokelaat": [   
  {
      "hetu": "010101A1234",
      "oppijanumero": "1.2.246.562.24.12345678901",
      "etunimet": [
        "Tuomas",
        "Ismo"
      ],
      "sukunimi": "Virtanen",
      "koulutustyyppi": "lukio",
      "tutkintotyyppi": "yoTutkinto",
      "uudelleenaloittaja": false,
      "kokelasnumero": 1,
      "kokeet": [
        { "koodi": "EA", "maksuton": false },
        { "koodi": "SC", "maksuton": false }
      ]
    },
    {
      "hetu": "020202A0202",
      "oppijanumero": "9.8.765.432.11.0987654421",
      "etunimet": [
        "Marja",
        "Ismo"
      ],
      "sukunimi": "Laaksonen",
      "koulutustyyppi": "lukio",
      "tutkintotyyppi": "yoTutkinto",
      "uudelleenaloittaja": false,
      "kokelasnumero": 1,
      "äidinkielenKoe": null,
      "pakollisetKokeet": [
        "EA"
      ],
      "ylimääräisetKokeet": [
        "SC"
      ]
    }
  ]
}
```

## Skeema

Ilmoittautumistiedot voi validoida alla olevaa skeemaa vastaan käyttämällä esim. jsonschemavalidator.net-palvelua.

```
{
  "$schema": "https://www.ylioppilastutkinto.fi/schemas/registration-2022",
  "type": "object",
  "properties": {
    "tutkintokerta": {
      "type": "string"
    },
    "koulunumero": {
      "type": "integer"
    },
    "kokelaat": {
      "type": "array",
      "items": {
        "anyOf": [
          {
            "type": "object",
            "properties": {
              "hetu": {
                "type": "string"
              },
              "oppijanumero": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "etunimet": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "sukunimi": {
                "type": "string"
              },
              "koulutustyyppi": {
                "type": "string",
                "enum": [
                  "lukio",
                  "ammatillinen",
                  "lukioJaAmmatillinen",
                  "tuntematon"
                ]
              },
              "tutkintotyyppi": {
                "type": "string",
                "enum": [
                  "yoTutkinto",
                  "korottaja",
                  "erillinenKoe"
                ]
              },
              "uudelleenaloittaja": {
                "type": "boolean"
              },
              "kokelasnumero": {
                "type": "integer"
              },
              "kokeet": {
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "koodi": {
                      "type": "string"
                    },
                    "maksuton": {
                      "type": "boolean"
                    }
                  },
                  "required": [
                    "koodi",
                    "maksuton"
                  ]
                }
              },
              "suoritetutKurssit": {
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "aine": {
                      "type": "string"
                    },
                    "oppimäärä": {
                      "type": "string"
                    },
                    "kursseja": {
                      "type": "integer"
                    }
                  },
                  "required": [
                    "aine",
                    "oppimäärä",
                    "kursseja"
                  ]
                }
              }
            },
            "required": [
              "hetu",
              "oppijanumero",
              "etunimet",
              "sukunimi",
              "koulutustyyppi",
              "tutkintotyyppi",
              "uudelleenaloittaja",
              "kokelasnumero",
              "kokeet"
            ]
          },
          {
            "type": "object",
            "properties": {
              "hetu": {
                "type": "string"
              },
              "oppijanumero": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "etunimet": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "sukunimi": {
                "type": "string"
              },
              "koulutustyyppi": {
                "type": "string",
                "enum": [
                  "lukio",
                  "ammatillinen",
                  "lukioJaAmmatillinen",
                  "tuntematon"
                ]
              },
              "tutkintotyyppi": {
                "type": "string",
                "enum": [
                  "yoTutkinto",
                  "korottaja",
                  "erillinenKoe"
                ]
              },
              "uudelleenaloittaja": {
                "type": "boolean"
              },
              "kokelasnumero": {
                "type": "integer"
              },
              "äidinkielenKoe": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "pakollisetKokeet": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "ylimääräisetKokeet": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "suoritetutKurssit": {
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "aine": {
                      "type": "string"
                    },
                    "oppimäärä": {
                      "type": "string"
                    },
                    "kursseja": {
                      "type": "integer"
                    }
                  },
                  "required": [
                    "aine",
                    "oppimäärä",
                    "kursseja"
                  ]
                }
              }
            },
            "required": [
              "hetu",
              "oppijanumero",
              "etunimet",
              "sukunimi",
              "koulutustyyppi",
              "tutkintotyyppi",
              "uudelleenaloittaja",
              "kokelasnumero",
              "äidinkielenKoe",
              "pakollisetKokeet",
              "ylimääräisetKokeet"
            ]
          }
        ]
      }
    }
  },
  "required": [
    "tutkintokerta",
    "koulunumero",
    "kokelaat"
  ]
}
```