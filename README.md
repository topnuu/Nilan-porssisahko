# Nilan VP18:n lattialämmitys pörssisähkön mukaan

Home Assistant ohjaa tässä Nilan VP18 M2 EK -poistoilmalämpöpumpun vesikiertoista lattialämmitystä sähkön hinnan, sääennusteen ja huonelämmön mukaan.

Lattiakierto lämpenee laitteen 9 kW:n sähkövastuksella (EK), joten jokainen lattiaan menevä kilowattitunti maksaa pörssihinnan mukaan. Betonilattia kuitenkin varaa lämpöä, joten lämmityksen voi ajoittaa halvemmille tunneille. Automaatio lataa lattiaa ennen kalliita jaksoja ja laskee sitä kalliina aikana, kunhan huone pysyy vähintään 20 asteessa. Sääennusteesta se näkee tulevat pakkaset ja lämmittää lattiaa etukäteen.

Kompressorin ilmalämmitys saa aina toimia ensin, koska se tuottaa lämmön halvimmalla. Automaatio säätää vain yhtä rekisteriä, lattian lämmityskäyrän siirtoa (HR 1804). Pumpun muut asetukset ja turvarajat pysyvät ennallaan.

## Kokonaisuus

```
Nilan CTS602  ⇄  RS485 (Cat6)  ⇄  USB–RS485-sovitin  ⇄  Raspberry Pi 5 / Home Assistant
                                                                ↑ WiFi
                                                     Nord Pool-hinnat, Met.no-ennuste
```

| Osa | Käytetty |
| --- | --- |
| Lämpöpumppu | Nilan VP18 M2 KF EK 3x400V HMI (CTS602-ohjain) |
| Sovitin | Waveshare USB TO RS485/422, galvaanisesti erotettu (FT232RL) |
| Kaapeli | Cat6 S/FTP, yksi kierretty pari A- ja B-linjoille |
| Ohjain | Raspberry Pi 5, virallinen 27 W:n virtalähde, Home Assistant OS |
| Data | Nord Pool (HA:n oma integraatio) ja Met.no |

## Tiedostot

| Polku | Sisältö |
| --- | --- |
| [`homeassistant/configuration.yaml`](homeassistant/configuration.yaml) | Modbus-sensorit, tasattu huonelämpö, hinta- ja ennustesensorit |
| [`homeassistant/automations.yaml`](homeassistant/automations.yaml) | Ohjausautomaatio |
| [`docs/kytkenta.md`](docs/kytkenta.md) | Modbus-kytkentä ja napajärjestyksen mittaus |
| [`docs/rekisterit.md`](docs/rekisterit.md) | Käytetyt CTS602-rekisterit |
| [`docs/ohjauslogiikka.md`](docs/ohjauslogiikka.md) | Tilat, perustelut ja esimerkkilaskelma |
| [`CHANGELOG.md`](CHANGELOG.md) | Testijakson löydökset ja korjaukset |

## Käyttöönotto

1. Kytke Modbus-väylä ohjeen [`docs/kytkenta.md`](docs/kytkenta.md) mukaan.
2. Lisää Home Assistantiin Nord Pool (alue FI) ja Met.no. Anna sääpalvelulle entiteettitunnus `weather.forecast_koti` tai vaihda tunnus tiedostoihin.
3. Kopioi `configuration.yaml`-tiedoston osiot omaan tiedostoosi ja korvaa paikkamerkit. `SARJAPORTTI` on sovittimen polku, jonka löydät kohdasta Asetukset → Järjestelmä → Laitteisto → Kaikki laitteet (`/dev/serial/by-id/...`). `NORDPOOL_CONFIG_ENTRY` on Nord Pool -integraation tunnus. Sen näet, kun avaat toiminnon `nordpool.get_prices_for_date` Toiminnot-työkalussa ja vaihdat YAML-tilaan.
4. Käynnistä Home Assistant kokonaan uudelleen (Asetukset → Järjestelmä → Käynnistä uudelleen). Pelkkä automaatioiden uudelleenlataus ei lataa uusia `sensor:`-osioita. Tarkista, että `sensor.huonelampo_tasattu` näkyy Tilat-näkymässä.
5. Lisää automaatio tiedostosta `automations.yaml`. Se alkaa koetilassa (`kirjoita: false`) ja kirjaa päätöksensä vain lokiin.
6. Seuraa lokikirjaa hakusanalla *Lattiaohjaus* ainakin vuorokauden. Kun päätökset näyttävät järkeviltä, vaihda `kirjoita: true`.

## Turvallisuus

Pumpun omat rajat, kuten menoveden maksimi ja vastuksen ylilämpösuoja, ovat aina voimassa, eikä automaatio kirjoita niihin. Automaatio itse pitää käyrän siirron välillä −6…+3 °C ja huonelämmön välillä 19–23 °C.

Jos Home Assistant kaatuu, pumppu jatkaa viimeisimmällä siirrolla. Jos poistat automaation käytöstä, palauta siirto käsin perusarvoon.

Modbus RTU:ssa ei ole tunnistautumista, joten pidä Home Assistant vain kotiverkossa tai VPN:n takana. Kytke väylä vain silloin, kun laite on jännitteetön. Pumpun 230/400 V:n puolen työt kuuluvat sähköasentajalle.

## Rajoitukset

Toteutus on tehty yhteen taloon eikä ole valmis tuote. Nilanin anturit ja rekisterit vaihtelevat mallin ja ohjelmaversion mukaan, joten tarkista omat arvosi pumpun Näytä data -valikosta ennen kuin kirjoitat mitään. Käyttö omalla vastuulla.
