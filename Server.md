Server on vajalik Maanteeameti GTFS andmete töötlemiseks ja esitamiseks seadmetele sobival kujul.

GTFS andmed Maanteeameti serveris on välja pandud suhteliselt suure (~20MB) zip-failina, see sisaldab kogu Eesti bussiaegu ja seda pole mõtet alla laadida igasse seadmesse eraldi: valdav enamus andmetest ei puuduta üksikut seadet, seade ei pruugi üldse suuta hakkama saada nii suure failiga, samuti pole mõtet ilmaasjata koormata serverit ja võrku.

Mõistlik oleks kasutada ühte keskset vahelüli, mis võtab andmeid Maanteametist (ja muudest allikatest) ja toimetab neid nii, et neid saaks kiiresti ja mugavalt ning võimalikult väikesemahuliste pakkidena seadmetele saata. See vahelüli (nimetame seda edaspidi serveriks) eraldaks seadmeid ülejäänud maailma keerukusest, andmete allikate muudatustest jms. Samuti server on loomulik lahendus selleks, et koguda seadmetelt telemeetria andmeid ja andurite väljundit.

Seega serveri ülesandeid võib jägada kaheks
1. Andmete import maanteeametist
2. Andmete väljastamine seadmetesse
3. Telemeetria
4. Andurite andmete kogumine

## Andmete import
Lähteandmed võib eristada harva ja sageli muutuvateks.

### Harva muutuvad andmed
Näiteks jäi mulje, et peatuste ja bussiliinide info (GTFS) muutub mitte sagedamini, kui kord ööpäevas.

***

GTFS andmete impordi algoritm:
* Aeg-ajalt (cron) käivitab importi:
    * Laetakse alla failide nimekiri aadressilt `http://peatus.ee/gtfs/`
    * Kontrollitakse, kas faili nimekirjas toodud muutmise kuupäeva ja kellaajaga on juba imporditud
    * Kui ei ole imporditud:
        * Laetakse alla fail `gtfs.zip`
        * `gtfs.zip` sisuks olevad failid pakitakse ükshaaval lahti ja imporditakse vastava nimega andmebaasitabelisse (nt `stop_times.txt` faili sisu läheb tabelisse `stop_times`):
            * tabel tehakse tühjaks (mysql `truncate table` käsuga)
            * andmed imporditakse
        * Peale impordi jäetakse meelde, et selle ajaga fail on imporditud
        * Allalaetud failid kustutatakse

***

### Sageli muutuvad andmed
TODO: näiteks busside liikumise info reaalajas (hilinemised!)

## Andmete väljastamine seadmetesse
Esimene versioon väljastas TAB-separated teksti aegadega ja liinide andmetega:
```
...
09:02:00	7	Kaupmehe - ERM - Ringtee	Ringtee
09:22:00	10	Rdt. jaam - Ringtee - Annelinn - Kvissentali	Kvissentali
09:32:00	7	Kaupmehe - ERM - Ringtee	Ringtee
09:32:00	9	Ringliin	E-Kaubamaja
09:50:00	10	Rdt. jaam - Ringtee - Annelinn - Kvissentali	Kvissentali
...
```
Teine versioon esitab andmed järgmisel kujul:
* Jooksev kellaaeg (3 baiti):
    * tunnid (1 bait)
    * minutid (1 bait)
    * sekundid (1 bait)
* Liinide arv (1 bait)
* _Liinide nimetused (`<Liinide arv>` korda):_
    * Liini lühinimi (C-string - lõpeb sümboliga `"\0"`)
    * Liini pikk nimetus (C-string - lõpeb sümboliga `"\0"`)
    * Suund (C-string - lõpeb sümboliga `"\0"`)
* Aegade arv (MSB)
* Aegade arv (LSB)
* _Aegade tabel (`<Aegade arv (MSB)> * 256 + <Aegade arv (LSB)>` korda):_
    * Saabumise kellaaeg, tunnid (1 bait)
    * Saabumise kellaaeg, minutid (1 bait)
    * Liini järjekorranumber liinide nimetuste tabelis (1 bait)

Nii saavutatakse teatud mahu kokkuhoidu võrreldes esimese versiooniga, samuti nii klientseadmel on lihtsam andmeid vastu võtta (vastuvõetud puhver säilitatakse mälus algsel kujul ning viidatakse õigetele kohtadele mälus).

## Telemeetria
TODO:

## Andurite andmete kogumine
TODO:

## Serveri implementatsioon
Kasutasin serverina minu valduses olevat pilveserverit dev.intellisoft.ee: 
* OS: `Ubuntu Linux`
* Veebiserver: `Apache`
* Andmebaasimootor: `MySQL`
* Skriptid kirjutatud `PHP`-s
* Ajatatud tegevuste käivitamiseks kasutatud `crontab`

Serveri kood: [server](/tihhanovski/tabloo/tree/main/server) kataloogis.

[Esileht](https://dev.intellisoft.ee/tabloo/) kuvab hetkel serveris olevaid GTFS andmeid struktureeritud kujul. Selle kaudu saab kätte ka konkreetse peatuse ajatabeli inimloetaval (nt [nii](https://dev.intellisoft.ee/tabloo/ask/?c=7820162-1&h=1)) ja seadme jaoks kohandatud kujul (nt [nii](https://dev.intellisoft.ee/tabloo/ask/?c=7820162-1)).

Konkreetse peatuse infot saab kätte järgmise URL-i kaudu `https://dev.intellisoft.ee/tabloo/ask/?c=<peatuse_kood>`

Näiteks Kolledži ees asuva Narvamäe (suunaga Narva maanteele) URL on: `https://dev.intellisoft.ee/tabloo/ask/?c=7820162-1`.

Inimloetaval kujul info saamiseks tuleb lisada URL-le `&h=1`, nt `https://dev.intellisoft.ee/tabloo/ask/?c=7820162-1&h=1`.


## Edasiarenduse ideid
* HTTP (üle TCP) ei pruugi olla kõige mõistlikum info ülekandmise viis (kasuliku ülekantud info kohta on päris palju lisabaite), seega tulevikus võib olla kasulik üle minna mõnele säästlikumale protokollile. 
* Võimalik kasutada ainult ANSI kodeeringus teksti. Unicode.