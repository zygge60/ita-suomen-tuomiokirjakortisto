# Itä-Suomen tuomiokirjakortisto – hakukone

Hakukone Kansallisarkiston Tuomiokirjakortiston Itä-Suomen osaan. Kortisto on tehty vuosina 1962–1973 Lappeen, Jääsken, Rannan ja Äyräpään kihlakuntien sekä Kymenkartanon läänin 1600-luvun tuomiokirjoista, ja se toimii niiden hakemistona vuosilta 1623–1700.

Hakukone yhdistää kortiston osat viitteen avulla: yksi tulos on yksi tuomiokirjan sivu ja kaikki sitä koskevat kortit.

## Käyttö

- **Selaimessa:** hakukone avautuu sivuston etusivulta (tiedosto `index.html`).
- **Omalla koneella:** lataa tiedosto `itasuomen-tuomiokirjakortisto.html` ja avaa se selaimella. Ohjelma on yksi tiedosto (noin 24 Mt). Se ei tarvitse asennusta, muita tiedostoja eikä verkkoyhteyttä.

Ohjelma vaatii selaimen, joka on päivitetty vuonna 2024 tai sen jälkeen (Chrome ja Edge 123, Firefox 120, Safari 17.5).

Käyttöohje on ohjelmassa kohdassa **Ohje ja aineisto**.

## Aineisto

| Kortiston osa | Kortteja | Viitteitä |
|---|---:|---:|
| Asiasanat (hakusanakortisto) | 47 829 | 64 091 |
| Suku- ja liikanimet | 14 713 | 20 518 |
| Henkilöt | 13 127 | 23 299 |
| Paikannimet | 8 631 | 11 814 |
| Ristimänimet | 1 566 | 2 528 |
| Suomenkieliset tekstikohdat | 604 | 719 |
| **Yhteensä** | **86 470** | **122 969** |

Viitteet osoittavat 24 548 tuomiokirjan sivulle. Asiasanoja on 1 275, ja ne on ryhmitelty 45 pääryhmään.

## Mitä ohjelmalla voi tehdä

- Hakea nimellä, arvolla tai ammatilla, asiasanalla, paikannimellä tai kotipaikalla ja kortin tekstin sanalla.
- Rajata haun pitäjään, vuosiin ja kortiston osaan.
- Yhdistää nimen kirjoitusasut (esimerkiksi Hämäläinen, Hämäläin ja Hämelein) ja käyttää jokerimerkkejä.
- Hakea useita henkilöitä kerralla merkeillä & (ja), / (tai) ja ! (ei).
- Selata nimiä ja paikkoja luettelona: suku- ja liikanimet, henkilöt, ristimänimet ja etunimet sekä paikannimet, paikkojen sijainnit ja henkilöiden kotipaikat. Saman nimen kirjoitusasut ovat yhdellä rivillä, ja napsautus hakee nimen.
- Rajata nimihaun kortiston osaan tarkenteella (`sukunimi:`, `henkilö:`, `ristimänimi:` tai `etunimi:`) ja hakea paikan koko nimellä lainausmerkeissä (`"Lappee"` ei löydä Lappeenrantaa).
- Avata kortin koko tekstin ja kortin kuvan Digihakemistossa tai Astiassa.
- Avata tuomiokirjan sivun arvioidun kuvan Digihakemistossa tai Astiassa.
- Kopioida tulokset tai ladata ne CSV-tiedostona.
- Tehdä sivusta valmiin kehotteen tekoälyavustimelle, johon Kansallisarkiston tuomiokirjojen sisältöhaku on kytketty.

## Hyvä tietää

- Kortit on litteroitu kuvista koneellisesti. Virheitä on jäänyt, ja 10 047 kortissa (12 %) koneelliset luennat eroavat eikä kohtaa ole tarkistettu kuvasta. Tärkeä tieto kannattaa tarkistaa kortin kuvasta ja tuomiokirjasta.
- Sivun vuosi, pitäjä ja käräjät on päätelty korteista.
- Linkki tuomiokirjan sivun kuvaan on arvio. Selaa tarvittaessa eteen tai taakse.
- Kortisto ei luettele kaikkea. Esimerkiksi rahvaan sukunimi on tarkoitettu kortitettavaksi vain silloin, kun se esiintyy pitäjässä ensimmäisen kerran.

Tarkemmat tiedot ovat ohjelman ohjeessa.

## Kortiston luettelot

Mukana on kortiston luettelo litteroituna PDF-tiedostoksi. 

- [Tuomiokirjakortisto_Ita-Suomi_ja_Lansi-Suomi_618661883.pdf](Tuomiokirjakortisto_Ita-Suomi_ja_Lansi-Suomi_618661883.pdf): Tuomiokirjakortisto Itä-Suomi ja Länsi-Suomi. Kortituksen tarkoitus ja periaatteet, kortitetut alueet, tuomiokirjasignumit, arkistolaatikoiden sisältö hakusanoittain ja hakusanojen aakkosellinen luettelo. 65 sivua.

Tiedostojen nimissä olevat numerot ovat aineistojen tunnuksia Kansallisarkiston Astia-palvelussa.

## Tiedostot

| Tiedosto | Sisältö |
|---|---|
| `index.html` | Hakukone. Sama tiedosto kuin seuraava, jotta ohjelma avautuu suoraan sivuston etusivulta. |
| `itasuomen-tuomiokirjakortisto.html` | Hakukone ladattavaksi omalle koneelle. |
| `Tuomiokirjakortisto_Ita-Suomi_ja_Lansi-Suomi_618661883.pdf` | Tuomiokirjakortisto Itä-Suomi ja Länsi-Suomi. |
| `LICENSE` | Ohjelmakoodin MIT-lisenssi. |

Korttitaulukoita ja ohjelmia, joilla hakukone rakennetaan, ei julkaista tässä vaiheessa.

## Lähde ja lisenssi

- **Aineisto:** Kansallisarkisto, Tuomiokirjakortisto, Itä-Suomen osa. Kortit ja luettelot on litteroitu Astia-palvelun kuvista.
- **Ohjelmakoodi:** MIT-lisenssi, katso [LICENSE](LICENSE). Lisenssi koskee ohjelmakoodia, ei kortistoaineistoa eikä luetteloita.
- **Kirjasimet:** Alegreya ja Alegreya Sans, SIL Open Font License 1.1.

Ohjelma perustuu Käkisalmen tuomiokirjakortiston hakukoneeseen.

## Tekijä

Jari Aro, jari.t.aro at gmail.com

Versio 1.1, 30.12.2026

Versiossa 1.1 lisättiin nimi- ja paikkaluettelot (*Kaikki nimet* ja *Kaikki paikat*), nimihaun tarkenteet ja paikan haku koko nimellä.
