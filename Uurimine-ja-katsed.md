## Bussiajad
Eestis liikuvate liinibusside info on koondatud maanteameti serverisse aadressil [http://peatus.ee/gtfs/](http://peatus.ee/gtfs/). Info on [GTFS](https://en.wikipedia.org/wiki/General_Transit_Feed_Specification) formaadis, mis on de-facto avaliku transpordi info levitamise standard (nt seda kasutab Google et bussiaegu oma kaartidele panna). GTFS on lihtne formaat, mida saab ilma suurema vaevata lugeda.

Kahjuks hetkel ei avalikusta Maanteeamet reaalaja infot busside kohta (võib-olla neil polegi seda infot, kõik bussifirmad ei pruugi seda infot reaalajas omadagi), aga Tartus see info on olemas, sest bussitablood seda kasutavad. Võib-olla tulevikus saab linnaga või vedajaga läbi rääkida ja sellele infole saada kuidagi ligi. Teoreetiliselt on ka teised võimalused, kuidas saada busside liikumise kohta infot (croudsourcing, tablood ise võivad busside saabumist/lahkumist jälgida).

## Elektroonika
Tänapäeva mikrokontrollerid on odavad ja võimsad ning nende abil saab mugavalt korraldada andmesidet ning juhtida ekraane.
Katsetasin kolledži tehnikaringis olevat [Arduino UNO ja LCD ekraani](https://www.arduino.cc/en/Tutorial/LibraryExamples/HelloWorld). 

Kui uurisin kolledžis, kas sellist projekti oleks võimalik läbi viia, soovitati mulle katsetada ESP32 kontrollerit ning I2C siini kaudu juhitavat LCD ekraani (kõik need seadmed on koolis olemas). 

Prototüübiks see sobib, aga edaspidi tuleb leida paremat ekraani (nii mõõtmetelt kui kuvatava info mahu poolest), näiteks “LED pixel panel”, ning valida teine andmeside (Wifi ei levi kaugele), kas mobiilne andmeside või LoraWAN, millest tuleb juttu allpool.

## Andmeside
Leidsin kaks (ja pool) tehnoloogiat

### Mobiilsidevõrk
näidisseade [Arduino MKR GSM 1400](https://store.arduino.cc/arduino-mkr-gsm-1400-1415)
* Plussid: Lihtne teha
* Miinused: andmeside on tasuline, operaatori ike

### LoraWan
näidisseade [Arduino MKR WAN 1300](https://store.arduino.cc/arduino-mkr-wan-1300-lora-connectivity-1414)

LoraWan-i kasutati ka [Smart Santander projektis](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5982603/).
* Plussid: Side on (vist) tasuta
* Miinused: aeglane, peab ise (vist) võrku ehitama (või siis maksma võrgu omanikule?)

### WiFi
Kuna see ei levi piisavalt kaugele, seda võib kasutada ainult prototüübi jaoks, aga kuna seade on olemas, prototüübi jaoks sellest piisab.
