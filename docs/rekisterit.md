# Käytetyt CTS602-rekisterit

Rekisterit ovat Nilanin Modbus-protokollakuvauksesta (CTS602 w. HMI350T, versio 23). Home Assistant käyttää osoitteita sellaisinaan, eikä niitä tarvitse siirtää yhdellä. Lämpötilat ovat sadasosa-asteina (arvo × 0,01).

Anturit vaihtelevat mallin mukaan. Tästä laitteesta puuttuvat huoneanturi T15 (rekisteri 215 näyttää 40,5 °C), poistoilma-anturi T3 ja paluuveden anturi T13. Omat anturisi näet pumpun Näytä data -valikosta.

## Luettavat (input-rekisterit)

| Rekisteri | Anturi | Mitä mittaa |
| --- | --- | --- |
| 201 | T1 | ulkoilma eli raitisilma |
| 202 | T2 | tulopuhallin, huoneisiin menevä ilma |
| 205 | T5 | lauhdutin |
| 206 | T6 | höyrystin |
| 210 | T10 | huoneista tuleva poistoilma, käytetään huonelämpönä |
| 211 | T11 | käyttövesi ylhäällä |
| 212 | T12 | käyttövesi alhaalla |
| 214 | T14 | lattian menovesi |
| 1002 |  | ohjaimen tila (4 valmius, 7 lämmitys, 12 keskuslämmitys, 13 sulatus) |
| 1800 |  | lattialämmityksen aktiivinen asetus |

## Asetukset (holding-rekisterit)

| Rekisteri | Asetus | Tämän laitteen arvo |
| --- | --- | --- |
| 1004 | huoneen asetusarvo | 20,0 °C |
| 1700 | käyttöveden yläosa (sähkö) | 40,0 °C |
| 1701 | käyttöveden alaosa (kompressori) | 45,0 °C |
| 1801 | lattian toimintatapa: 0 vain pumppu ja jäätymissuoja, 1 aina, 2 vain kun huone on kylmä | 1 |
| 1802 | menoveden minimi | 20,0 °C |
| 1803 | menoveden maksimi | 36,0 °C |
| 1804 | käyrän siirto, automaatio kirjoittaa tähän | −2,0 °C |
| 1805 | lämmityskäyrä 1–10 | 2 |
| 1807 | lattian lämmitystapa: 0 pois, 1 sähkö, 2 lämpöpumppu, 3 molemmat | 1 |

## Kirjoittaminen

Nilan vaatii holding-rekistereihin funktion 16 (write multiple registers). Home Assistantin `modbus.write_register` käyttää sitä, kun arvo annetaan listana:

```yaml
action: modbus.write_register
data:
  hub: nilan
  slave: 30
  address: 1804
  value: [65336]   # -2,0 °C
```

Rekisteri on etumerkitön, joten negatiivinen arvo kirjoitetaan kahden komplementtina: 65536 + (asteet × 100). Esimerkiksi −1,0 °C on 65436 ja −2,0 °C on 65336.
