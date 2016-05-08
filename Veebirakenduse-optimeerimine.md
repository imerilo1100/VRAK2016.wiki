### Optimeerimise eelsed näitajad

Veebilehe hindamiseks kasutame Google PageSpeed tööriista, mis analüüsib veebilehe laadimiskiirust, kasutajasõbralikkust ja annab soovitusi kuidas ja milliseid vigu parandada.

![](https://github.com/andrepeedosaar/php-helloworld/blob/master/images/opt_algus.png)

Analüüsi käigus välja tulnud probleemid, mis mõjutavad laadimisaegu:
* JavaScript failide väiksemaks tegemine
* Laadida veebilehe header-is olevad failid cache-i, nii ei pea pöörduma serveri poole.
* Kokkupakkimise sisselülitamine
* HTML-i faili väiksemaks tegemine

Kasutades Google Chrome tööriistu lehe laadimisaja mõõtmiseks saime 10 korra keskmiseks 569,7 ms.

### Optimeerimisel kasutatavad lahendused

### Lahenduste kasutamise kirjeldus

### Näitajad peale optimeerimist

![](https://github.com/andrepeedosaar/php-helloworld/blob/master/images/opt_lopp.png)