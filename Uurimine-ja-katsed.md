##Bussiajad
Avastasin, et Eestis liikuvate liinibusside info on koondatud maanteameti serverisse aadressil http://peatus.ee/gtfs/ [2]. Info on GTFS formaadis, mis on de-facto avaliku transpordi info levitamise standard (nt seda kasutab Google et bussiaegu oma kaartidele panna) [3]. GTFS on lihtne formaat, mida saab ilma suurema vaevata lugeda.

Kahjuks hetkel ei avalikusta Maanteeamet reaalaja infot busside kohta (võib-olla neil polegi seda infot, kõik bussifirmad ei pruugi seda infot reaalajas omadagi), aga Tartus see info on olemas, sest bussitablood seda kasutavad. Võib-olla tulevikus saab linnaga või vedajaga läbi rääkida ja sellele infole saada kuidagi ligi. Teoreetiliselt on ka teised võimalused, kuidas saada busside liikumise kohta infot (croudsourcing, tablood ise võivad busside saabumist/lahkumist jälgida).

##Elektroonika
Tänapäeva mikrokontrollerid on odavad ja võimsad ning nende abil saab mugavalt korraldada andmesidet ning juhtida ekraane.
Katsetasin kolledži tehnikaringis olevat Arduino UNO ja LCD ekraani [4], 

Kui uurisin kolledžis, kas sellist projekti oleks võimalik läbi viia, soovitati mulle katsetada ESP32 kontrollerit ning I2C siini kasutavat LCD ekraani (kõik need seadmed on koolis olemas). 

Prototüübiks see sobib, aga edaspidi tuleb leida paremat ekraani (nii mõõtmetelt kui kuvatava info mahu poolest), näiteks “LED pixel panel”, ning valida teine andmeside (Wifi ei levi kaugele), kas mobiilne andmeside või LoraWAN [5].

##Andmeside
Leidsin kaks (ja pool) tehnoloogiat

###Mobiilsidevõrk
nt Arduino MKR GSM 1400
* Plussid: Lihtne teha
* Miinused: andmeside on tasuline, operaatori ike

###LoraWan
nt Arduino MKR WAN 1300 
Seda kasutati ka Smart Santander projektis [viide?]
* Plussid: Side on (vist) tasuta
* Miinused: aeglane, peab ise (vist) võrku ehitama (või siis maksma võrgu omanikule?)

###WiFi
Kuna see ei levi piisavalt kaugele, seda võib kasutada ainult prototüübi jaoks, aga kuna seade on olemas, prototüübi jaoks sellest piisab.
