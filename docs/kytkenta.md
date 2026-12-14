# Modbus-kytkentä

Nilan VP18 M2:n CTS602-ohjaimessa on vakiona Modbus RTU -väylä (RS485). Väylä tulee laitteen päällä olevaan 8-napaiseen WAGO 734 -pistokkeeseen, jonka kautta kulkevat myös ohjauspaneeli (HMI) ja T1-anturi.

## Napajärjestys

Nilanin asennusohje (VP 18 M2 EK, CTS602 HMI) antaa navoille nämä tehtävät:

| Napa | Toiminto | Kytkentä |
| --- | --- | --- |
| 1 | GND | sovittimen PE, tarvittaessa |
| 2 | HMI B2 | paneeli, älä koske |
| 3 | HMI A2 | paneeli, älä koske |
| 4–5 | käyttäjävalinta 1 | tyhjä |
| 6 | Modbus A1 (+) | sovittimen TA (A+) |
| 7 | Modbus B1 (−) | sovittimen TB (B−) |
| 8 | 12 V | ei kytketä koskaan |

A ja B kulkevat saman kierretyn parin johtimissa, esimerkiksi Cat6:n sinisessä ja sinivalkoisessa. GND otetaan eri parista. Teippaa käyttämättömät johtimet ja kaapelin suoja pumpun päässä.

## Napajärjestyksen mittaus

Kuvista ei näe luotettavasti, kumpi pistokkeen pää on napa 1, ja navan 8 12 V voi rikkoa sovittimen. Siksi mittasin suunnan ennen kytkentää:

1. Virta päälle, pistoke irti ja mittari DC-jännitteelle.
2. Musta piikki rasian oletettuun napaan 1, punainen napaan 8.
3. Mittari näytti −12 V, eli suunta oli päinvastainen. Kun rasiaa katsoo edestä, napa 8 on vasemmalla ja napa 1 oikealla.
4. GND:hen verrattuna napa 6 näytti 3,2 V ja napa 7 0,1 V. RS485-väylän lepotilassa A on ylhäällä ja B alhaalla, joten väylä on elossa ja linjat ovat oikein päin.

WAGO 734 -pistokkeessa johdin lukittuu jouseen. Paina pieni tasapäinen meisseli (2,5 mm) avausaukkoon, työnnä johdin pohjaan ja vedä meisseli pois.

## Sovitin ja väylän asetukset

Waveshare USB TO RS485/422 Isolated Converter käyttää RS485-tilassa ruuveja PE, TA (A+) ja TB (B). RA ja RB jäävät tyhjiksi, ja 120 Ω:n päätevastus kytketään sovittimen jumpperilla.

Väylän asetukset ovat 19200 baud, 8 databittiä, parillinen pariteetti, 1 stop-bitti ja osoite 30.

Jos väylä ei vastaa ja vain TXD-valo vilkkuu, vaihda ensin A ja B keskenään. Jos sekään ei auta, kytke GND navasta 1 sovittimen PE-ruuviin.
