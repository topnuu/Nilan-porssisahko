# Muutokset

## 2026-12-14

Iltapäivän lokissa huonelämpö oli joka merkinnässä tasan 20 °C. Tasattu sensori ei ollut latautunut, koska Home Assistantia ei ollut käynnistetty kokonaan uudelleen, ja automaatio käytti oletusarvoa. Siksi se valitsi 44–46 sentin huipussa tilan kallis_suojaus eikä laskenut lattiaa. Nyt automaatio käyttää suoraa huonelämpöä, jos tasattu arvo puuttuu.

Automaatio putosi pois käytöstä, koska `automations.yaml`-tiedoston sisennykset menivät puhelimella muokatessa sekaisin. Kirjoitin tiedoston uudelleen tietokoneella.

Korjattu logiikka teki ensimmäisen päätöksensä klo 6.15: se latasi lattiaa ennen 36 sentin aamuhuippua.

## 2026-12-13

Kiinteä 15 sentin raja olisi laskenut lattiaa 17 sentin hinnalla, vaikka tulevan vuorokauden keskihinta oli 27 snt. Nyt kallis tila vaatii lisäksi, että hinta ylittää tulevan keskihinnan. Halpa tila ja esilataus mitataan nekin suhteessa tuleviin hintoihin.

Huonelämpö hyppäsi 22,3 asteesta 19,5 asteeseen vartissa, kun pumppu oli juuri ollut sulatuksessa (tila 13). Poistoilma-anturi näyttää sulatuksen ympärillä hetken väärin, joten ohjaus käyttää nyt huonelämmön tunnin mediaania.

## 2026-12-12

Keskihinta laskettiin 12 tuntia taakse ja eteen. Edellisillan kalliit tunnit nostivat sen 10,2 senttiin, ja yön tasaiset 6,4 sentin hinnat näyttivät siksi halvoilta. Nyt keskihinta lasketaan vain tulevista tunneista.

Rekisteri 215 näytti huonelämmöksi 40,5 °C ja 213 paluuvedeksi 0,0 °C, koska näitä antureita ei ole tässä mallissa. Huonelämpö luetaan nyt poistoilma-anturista T10 (210), ja paluuvesi jäi pois.

Kirjoitustesti onnistui: käyrän siirto −2,0 → −1,0 → −2,0. Automaatio otettiin käyttöön koetilassa (`kirjoita: false`).

## 2026-12-11

Modbus-väylä kytkettiin napoihin 6 (A+) ja 7 (B−), ja napajärjestys mitattiin ennen kytkentää. Home Assistant lukee pumpun lämpötilat ja asetukset, ja mukaan tulivat Met.no-ennuste ja Nord Pool -hinnat.
