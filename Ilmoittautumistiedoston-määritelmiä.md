## Ilmoittautumistiedoston määritelmiä (Tämä ei vastaa käytössä olevaa, ks. https://github.com/digabi/registry/wiki/Ilmoittautuminen-2018)

* Tutkintokerta on aina muotoa \<vuosi\>\<vuodenaika\>. Vuodeneaika on joko `K` (kevät) tai `S` (syksy), esim. 2015K.
* Jos kokelaalla ei ole suomalaista henkilötunnusta, `hetu`-kenttään laitetaan syntymäaika. YTL antaa kokelaalle kirjoituksia varten korvikehetun, joka on muotoa \<syntymäaika\>-U\<3 numeroa\>, esim. 010199-U103.
* Jos kokelaalla ei ole suomalaista hetua ja hän on jo osallistunut johonkin ylioppilaskokeeseen, niin hänen tulee käyttää YTL:ltä aiemmin saatua korvikehetua. Jos korvikehetu ei ole tiedossa, sitä voi kysyä YTL:ltä.
* Mikäli kokelaan tiedot löytyvät Väestötietojärjestelmästä ylikirjoitetaan kenttien `etunimet` ja `sukunimi` arvot.
* Oppijanumero on OPH:n antama oppijanumero, jonka muoto on 1.2.246.562.24.[0-9]{11}. Jos kokelaalla ei ole oppijanumeroa niin kentän arvo on null.
* Koulutustyypiksi valitaan kokelaan koulutustausta tai tuntematon jos se ei ole tiedossa. Ylioppilastutkintoa suorittavalla kokelaalla täytyy kuitenkin aina olla tunnettu koulutus määriteltynä.
* Jos henkilö uudelleenaloittaa tutkintoaan, niin uudelleenaloittaessa asetetaan `uudelleenaloittaja` kenttään arvo `true`. Kun tutkinto on jo uudelleenaloitettu asetetaan `uudelleenaloittaja`-kenttään arvo `false`.
* Oppilaitos antaa jokaiselle kokelaalleen kokelasnumeron tutkintokertaa varten. Kokelasnumerot ovat numeroita 1:stä 999:n. Oppilaitos ei voi vaihtaa kokelaan kokelasnumeroa sen antamisen jälkeen.
* `äidinkielenKoe` on kokelaan valitseman pakollisen äidinkielen ja kirjallisuuden kokeen tiedot tai `null` jos kokelas ei tällä tutkintokerralla ilmoittaudu äidinkielen ja kirjallisuuden kokeeseen. Kokeen tiedot sisältävät  kokeen koodin (esim. `"A"`, `"A5"`, `"O"`, `"Z"`) sekä tiedon siitä, minkätyyppiseen kokeeseen kokelas osallistuu. 
* Kokeiden tyypit ovat:
  * Tavanomainen koe (`"regular"`)
  * Ääniaineistoltaan rajoitettu koe (`"audioRestricted"`)
  * Näkövammaisen apuvälineillä suoritettava koe (`"assistiveDevice"`)
* `pakollisetKokeet` ja `ylimääräisetKokeet` ovat listoja niistä kokeista, joihin kokelas tällä tutkintokerralla osallistuu sekä tieto siitä, minkätyyppiseen kokeeseen kokelas osallistuu (kts. yllä).
* Suoritetut kurssit, niiden tasot ja kurssimäärät tulee siirtää jokaisen ilmoittautumisen yhteydessä. Erillistä kurssisiirtoa, jota tehtiin ennen vuotta 2017, ei enää tehdä. Kursseista täytyy siirtää ne, jotka ovat samoja aineita kuin mihin kokelas ilmoittautuu; kaikkien suoritettujen tasojen kurssit täytyy siirtää. Esim. Jos kokelas ilmoittautuu lyhyen matematiikan kokeeseen täytyy siirtää pitkän ja lyhyen matematiiken suoritetut kurssit. **Kentän käyttö on päättynyt.**

## Esimerkki:

```json
{
  "tutkintokerta": "2016S",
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
      "äidinkielenKoe": null,
      "pakollisetKokeet": [
        {
          "koodi": "EA",
          "tyyppi": "regular"
        }
      ],
      "ylimääräisetKokeet": [
        {
          "koodi": "SC",
          "tyyppi": "regular"
        }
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

## Schema

Ilmoittautumistiedot voi validoida alla olevaa skeemaa vastaan käyttämällä esim. [jsonschemavalidator.net](https://www.jsonschemavalidator.net)-palvelua.

```json
{
  "$schema": "https://www.ylioppilastutkinto.fi/schemas/registration-2018",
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
            "enum": ["lukio", "ammatillinen", "lukioJaAmmatillinen", "tuntematon"]
          },
          "tutkintotyyppi": {
            "type": "string",
            "enum": ["yoTutkinto", "korottaja", "erillinenKoe"]
          },
          "uudelleenaloittaja": {
            "type": "boolean"
          },
          "kokelasnumero": {
            "type": "integer"
          },
          "äidinkielenKoe": {
            "type": ["null", "object"],
            "properties": {
               "koodi": { "type": "string" },
               "tyyppi":  { 
                 "type": "string",
                 "enum": ["regular", "assistiveDevice", "audioRestricted"]
                }
            }
          },
          "pakollisetKokeet": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "koodi": { "type": "string" },
                "tyyppi":  { 
                  "type": "string",
                  "enum": ["regular", "assistiveDevice", "audioRestricted"]
                }
              }
            }
          },
          "ylimääräisetKokeet": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "koodi": { "type": "string" },
                "tyyppi":  { 
                  "type": "string",
                  "enum": ["regular", "assistiveDevice", "audioRestricted"]
                }
              }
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
    }
  },
  "required": [
    "tutkintokerta",
    "koulunumero",
    "kokelaat"
  ]
}
```