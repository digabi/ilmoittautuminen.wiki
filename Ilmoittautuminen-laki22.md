# Muutokset ilmoittautumistietoihin vuoden 2022 alusta

Vuoden 2022 keväällä tutkinnon aloittavat kokelaat eivät enää valitse pakollisia ja ylimääräisiä kokeita. Tämä aiheuttaa muutoksia ilmoittautumis-skeemaan. 

Syksyllä 2021 lukion aloittaneilla on mahdollisuus suorittaa ylioppilastutkinto maksuttomasti viiden ensimmäisen kokeen osalta. Tieto tästä tulee myös uuteen ilmoittautumis-skeemaan.

## Keitä muutos koskee

Muutos koskee kokelaita, jotka aloittavat tutkinnon suorittamisen keväällä 2022. Heidän tulee ilmoittautua tutkintokertaan `kokelaat` listan tietueessa sijaitsevassa `kokeet` listalla. 

Kokelaat, jotka ovat aloittaneet tutkinnon suorittamisen ennen kevättä 2022, ilmoittautuvat `kokelaat` listan tietueessa sijaitsevilla `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kentillä. 

`kokelas` listan yhdessä tietueessa saa olla vain joko `kokeet` lista tai `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kentät.

[Lue lisää muutoksista](https://www.ylioppilastutkinto.fi/ylioppilastutkinto/k2022-tutkintouudistus)

## Uusi `kokeet` lista 
`kokeet` lista sijaitsee ilmoittaumis-skeeman `kokelaat` listan tietueessa. `kokeet` listan tietueessa on kaksi kenttää. 

* `koodi` kenttään laitetaan koekoodi, johon ilmoittaudutaan. 
* `maksuton` kenttä sisältää tiedon onko kokelas valinnut kyseisen kokeen maksuttomaksi. 

### Esimerkki

```
 "kokeet": [
   { "koodi": "EA", "maksuton": false },
   { "koodi": "SC", maksuton: false }
 ]
```

### Maksuttomuus 

Maksuton koesuoritus on mahdollinen syksyllä 2021 lukion aloittaneille. Jos kokelas kuuluu syksyllä 2021 lukion aloittaneisiin, hänelle tulee valita viisi ensimmäistä koetta uusintoineen maksuttomaksi asettamalla `maksuton` tietue arvoon `false`. Kokelaille, jotka ovat aloittaneet ennen syksyä 2021, kaikki kokeet ovat maksullisia ja kenttä tulee asettaa `true` arvoon.

Viisi maksutonta koetta voi jakautua useamman tukintokerran yli, niitä ei tarvitse valita ensimmäisenä ilmoittautumiskertana.

Jonkin verran kokelaita on aloittanut lukion ja tutkinnon syksyllä 2021 ja he näin ollen kuuluvat maksuttomuuden piiriin. He ilmoittautuvat vanhalla skeemalla, josta puuttuu `maksuton` kenttä. Tällaisten kokelaiden maksuttomuus hoidetaan jälkikäteen Ylioppilastutkintolautakunnassa yhteistyössä lukioiden kanssa. 

## Korottajat ja erilliskokeen suorittajat

Korottajat ja erilliskokeen suorittajat voivat ilmoittautua toistaiseksi vielä molemmilla tavoilla, joko `kokeet` listalla tai `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kentillä. 

Korottajien ja erilliskokeiden suorittajien ilmoittautuminen suositellaan kuitenkin tehtävän uudella `kokeet` listalla, koska `äidinkielenKoe`, `pakollisetKokeet` ja `ylimääräisetKokeet` kenttien tuki poistuu, kun kokelaat, jotka ovat aloittaneet ennen kevättä 2022, ovat kaikki valmistuneet tai epäonnistuneet tutkinnossa. Näin ollen järjestelmään ei tarvita tässä vaiheessa enää tehdä muutoksia.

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
      ],
      "suoritetutKurssit": [
        {
          "aine": "E",
          "oppimäärä": "A",
          "kursseja": 9
        },
        {
          "aine": "GE",
          "oppimäärä": "Z",
          "kursseja": 2
        }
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
      ],
      "suoritetutKurssit": [
        {
          "aine": "E",
          "oppimäärä": "A",
          "kursseja": 9
        },
        {
          "aine": "GE",
          "oppimäärä": "Z",
          "kursseja": 2
        }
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
                "type": "string"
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
              "kokeet",
              "suoritetutKurssit"
            ]
          },
          {
            "type": "object",
            "properties": {
              "hetu": {
                "type": "string"
              },
              "oppijanumero": {
                "type": "string"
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
              "ylimääräisetKokeet",
              "suoritetutKurssit"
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