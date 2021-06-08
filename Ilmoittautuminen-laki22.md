# Muutokset ilmoittautumistietoihin vuoden 2022 alusta

Vuoden 2022 keväällä tutkinnon aloittavat kokelaat eivät enää valitse pakollisia ja ylimääräisiä kokeita. Ilmoittautumistietoihin tulee vastaavat muutokset. 

Kokelaat, jotka aloittavat tutkinnon suorittamisen vuoden 2022 keväällä, ilmoittautuu tutkintokertaan "kokelas" kentässä sijaitsevalla "kokeet" kentällä. Kokelaat, jotka ovat aloittaneet ennen vuoden 2022 kevättä, ilmoittautuvat vieläkin "äidinkielenKoe", "pakollisetKokeet" ja "ylimääräisetKokeet" kentillä. 

## Kokeet kenttä 
"Kokeet" kenttä sijaitsee ilmoittaumistietojen "kokelaat" kentässä. "kokeet" kentässä on kaksi kenttä. 

"koodi" kenttään laitetaan koekoodi, johon ilmoittaudutaan. 
"maksuton" kenttä sisältää tiedon onko kokelas valinnut kyseisen kokeen maksuttomaksi. 

### Maksuttomuus 

Maksuton koesuoritus on mahdollinen 2021 syksyllä lukion aloittaneille. Jos kokelas kuuluu 2021 syksyllä aloittaneisiin, hänen tulee valita viisi ensimmäistä koetta uusintoineen maksuttomaksi. Kokelaille, jotka ovat aloittaneet ennen 2021 syksyä, kaikki kokeet ovat maksullisia ja kenttä tulee asettaa "true" arvoon.

## Esimerkki json

{
  "tutkintokerta": "2021S",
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
        { "koodi": "SC", maksuton: false }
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