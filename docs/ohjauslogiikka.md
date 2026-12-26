# Ohjauslogiikka

Automaatio päättää joka vartti lattian käyrän siirron. Siirto nostaa tai laskee koko lämmityskäyrää, joten menovesi muuttuu yhtä monta astetta ja ulkolämpökompensointi säilyy. Automaatio käy ehdot läpi ylhäältä alas, ja ensimmäinen täyttyvä ratkaisee.

| Tila | Ehto | Käyrän siirto | Perustelu |
| --- | --- | --- | --- |
| hätäjarru | huone alle 19 °C | −2 (normaali) | asumismukavuus menee säästön edelle |
| pito | huone yli 25 °C | ennallaan | lukema on saunan tai uunin lämmittämää poistoilmaa, ei huonelämpö |
| kallis | hinta vähintään 15 snt ja yli tulevan keskihinnan, huone yli 20,5 °C (jo laskettuna yli 20 °C) | −4 (pakkasella −3 tai −2) | lattiaan varattu lämpö riittää, ja kompressori hoitaa loput |
| kallis_suojaus | kuten edellä, mutta huone 20 °C tai alle | −2 | huone ei saa laskea 19 asteeseen kalliinakaan aikana |
| yläraja | huone 23 °C tai yli (jo ladattuna), muuten 22,5 °C tai yli | −2 | lattiaa ei ladata liian lämpimäksi |
| esilataus | kallis jakso tulossa 6 tunnin sisällä ja nyt vähintään 3 snt halvempaa | 0 | betoni varaa lämmön ennen huippua |
| pakkanen | ennusteessa alle −15 °C ja yli 8 astetta nykyistä kylmempää | 0 | hidas lattia ehtii lämmetä ennen pakkasta |
| halpa | hinta vähintään 3 snt alle tulevan keskihinnan | 0 | sähkövastus käy halvoilla tunneilla |
| normaali | mikään edellisistä ei täyty | −2 | asentajan perustaso |

Huonelämpö on poistoilman (T10) tunnin mediaani. Hinnoissa on mukana alv, ja keskihinta lasketaan vain tulevista tunneista.

## Hystereesi ja pitoaika

Huonerajoilla on puolen asteen hystereesi, jotta 19,9 ja 20,1 asteen vaihtelu ei vaihda tilaa joka vartti. Automaatio ei tarvitse erillistä muistia, koska nykyinen käyrän siirto kertoo, onko lattiaa jo laskettu tai ladattu. Lisäksi siirtoa muutetaan enintään kerran tunnissa. Hätäjarru on poikkeus ja toimii heti.

## Sauna ja uuni

Huonelämpö luetaan poistoilmasta, joten sauna ja uuni näkyvät siinä suoraan. Joulun aikaan lukema nousi kolmesti noin 30 asteeseen pariksi tunniksi. Tunnin mediaani ei poista näin pitkää piikkiä, joten yli 25 asteen lukemalla automaatio jättää siirron ennalleen. Pysyvä korjaus olisi erillinen huonelämpömittari.

## Kompressori ensin

Poistoilmalämpöpumpun kompressori tuottaa arviolta 2,5 kilowattituntia lämpöä yhdellä kilowattitunnilla sähköä, kun lattian vastus tuottaa vain yhden. Nilanin edustaja neuvoi samaa: ilmanvaihdon lämmitys ensin ja lattia lisälämpönä. Siksi automaatio lataa lattiaa maltillisesti eikä nosta huonetta yli 23 asteen. Muuten kompressori joutuisi seisomaan, ja halpaa lämpöä korvautuisi kalliimmalla.

## Pakkasporrastus

Kovalla pakkasella vastus kantaa suuren osan peruskuormasta, joten kalliina aikana automaatio laskee lattiaa sitä vähemmän, mitä kylmempää on.

| Ulkoilma | Lasku kalliina aikana |
| --- | --- |
| yli −5 °C | 2 °C |
| −5…−15 °C | 1 °C |
| alle −15 °C | ei laskua |

## Kustannusrakenne

Pörssihinnan päälle tulee jokaiselle kilowattitunnille noin 8,4 snt (sis. alv): siirto 4,99, sähkövero 2,81, huoltovarmuusmaksu 0,11 ja myyjän marginaali 0,46 snt. Yleissiirrossa nämä ovat samat vuorokauden ympäri, joten kun lämmitystä siirtää ajassa, säästö on pörssihintojen erotus.

## Esimerkki: 14.12.2026 klo 6

| | Klo 6.00, vanha logiikka | Klo 6.15, korjattu logiikka |
| --- | --- | --- |
| Hinta nyt | 17,1 snt | 18,5 snt |
| Kallein hinta seuraavan 6 h aikana | 36,0 snt | 36,0 snt |
| Tulevan vuorokauden keskihinta | 32,1 snt | 32,3 snt |
| Ulkoilma / kylmin ennuste | −5,9 / −10,0 °C | −5,7 / −10,0 °C |
| Päätös | kallis, siirto −2 → −3 | esilataus, siirto −2 → 0 |

Vanha logiikka vertasi hintaa vain 15 sentin rajaan ja olisi laskenut lattiaa. Korjattu logiikka vertaa hintaa tulevaan 36 sentin huippuun, joten 18,5 snt on sille halpaa, ja se lataa lattiaa heti.

| Lämmön lähde | Lämmön hinta / kWh |
| --- | --- |
| vastus nyt, 18,5 snt | noin 27 snt |
| vastus huipussa, 36 snt | noin 44 snt |
| kompressori huipussa (arvio COP 2,5) | noin 18 snt |

Kun vastuksen kilowattitunnin siirtää huipulta aikaisemmaksi, se säästää noin 17 snt. Jos lataus siirtää esimerkiksi 10 kWh päivässä, säästö on noin 1,70 €. Todellinen määrä selviää vasta kulutusdatasta.
