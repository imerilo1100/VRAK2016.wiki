### Optimeerimise eelsed näitajad

Veebilehe hindamiseks kasutame Google PageSpeed tööriista, mis analüüsib veebilehe laadimiskiirust, kasutajasõbralikkust ja annab soovitusi kuidas ja milliseid vigu parandada.

![](https://github.com/imerilo1100/VRAK2016/blob/master/images/opt_algus.png)
![](https://github.com/imerilo1100/VRAK2016/blob/master/images/laadimis_info.png)

Kasutades Google Chrome tööriistu lehe laadimisaja mõõtmiseks saime 10 korra keskmiseks 569,7 ms.

### Mida on vaja optimeerida

Analüüsi käigus välja tulnud probleemid, mis mõjutavad laadimisaegu:
* JavaScript failide väiksemaks tegemine
* Laadida veebilehe header-is olevad failid cache-i, nii ei pea pöörduma serveri poole.
* Kokkupakkimise sisselülitamine
* HTML-i faili väiksemaks tegemine

### Lahenduste kasutamise kirjeldus

* Optimeerimise käigus sai kustutatud ebavajalik JavaScripti teek
* Vahetatud välja tavaline jQuery-ui teek välja "min" versiooni vastu, sest selle maht on väiksem ja laeb kiiremini.
Tavaline teek oli 112 kb suur ja laadis 284 ms, "min" versioon 33.1 kb suur ja laadis 126 ms.
* Väiksemaks sai ka tehtud CSS fail, mille suurus vähenes 0,3 kb ja laadimisaeg vähenes 16 ms võrra.
* Teised vead, mida PageSpeed toob välja jäid parandamata kuna nende mõju kiiruse paranemisele on marginaalne, sest
failide suurused muutusid samapalju nagu CSS faili puhul. Sellega kannatab ka koodist arusaamine ja muudab selle raskemini loetavaks. 

### Näitajad peale optimeerimist

![](https://github.com/andrepeedosaar/php-helloworld/blob/master/images/opt_lopp.png)
![](https://github.com/andrepeedosaar/php-helloworld/blob/master/images/laadimis_info_lopp.png)

Veebilehe 10 korra keskmine laadimisaeg peale muudatusi on 455 ms. Laadimisaeg paranes keskmiselt 114,7 ms.