Kun lukioille luovutetaan tutkinnon tulokset voi lukio ladata tutkintopalvelusta csv-tiedosto `koulu_nro`\_koekohtaisetpisteet_poangperprov\_`tutkintokerta`.csv, jossa on seuravat sarakkeet.

* `koulu_nro`: YTL:n hyödyntämä lukion nelinumeroinen tunniste	
* `kokelaslaji`: arvo `-` (käytöstä poistunut tieto)
* `kokelasnumero`: lukion ilmoittautumishetkellä ilmoittama tunniste
* `hetu`: suomalainen henkilötunnus. Jos kokelaalla ei ole suomalaista henkilötunnusta, YTL antaa kokelaalle kirjoituksia varten korvikehetun, joka on muotoa \<syntymäaika\>-U\<3 numeroa\>, esim. 010199-U103.
* `koe`: ks. [Ylioppilastutkinnon kokeet](https://github.com/digabi/ilmoittautuminen/wiki/Ylioppilastutkinnon-kokeet)
* `tutkintokerta`: tutkintokerta on muotoa \<vuosi\>\<vuodenaika\>. Vuodeneaika on joko K (kevät) tai S (syksy), esim. 2015K.
* `tehtavapisteet`: pilkulla eroteltu lista tehtäväkohtaisista pisteistä
* `yhteispisteet`: kokeesta saadut lopulliset pisteet, kun tehtäväkohtaiset pisteet on laskettu yhteen, vähennetty mahdolliset liian moneen tehtävään vastaamisen aiheuttamat pistevähennykset sekä lisätty mahdolliset hyvityspisteet 
* `arvosana`: [arvosana](https://www.finlex.fi/fi/laki/ajantasa/2019/20190612#P6) muutettuna kirjaimeksi: L (laudatur), E (eximia cum laude approbatur), M (magna cum laude approbatur), C (cum laude approbatur), B (lubenter approbatur), A (approbatur) ja I (improbatur). Ennen kevättä 2022 aloitetuissa tutkinnoissa I on jaoteltu kompensaatiokategorioihin I+, I, I-, I=. K tarkoittaa [keskeytettyä](https://www.finlex.fi/fi/laki/ajantasa/2019/20190502#P14) koetta.

[Esimerkkitiedosto](https://github.com/digabi/ilmoittautuminen/blob/master/9999_koekohtaisetpisteet_poangperprov_2022K.csv)