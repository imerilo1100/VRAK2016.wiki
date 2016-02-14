Hinnatavad võtted: 
    Tehnilised võtted (norm 76 punkti):
        Lihtsad võtted (1p/võte):
            Andmete salvestamine andmebaasi
            Andmebaasi andmete esitamine (sh. JOIN lause)
            Agregeeritud andmete esitamine
            Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (Soovitatud raamat: JavaScript: The Good Parts - võimalik laenutada ka kooli raamatukogust)
            Leheosade hilisem laadimine
            interaktiivne ehk rakendusesisene abiinfo
            AJAX viited (bookmarks)
            Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
            CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili
            Rakenduse koodirepositooriumi üles seadmine (tähtajaline, 1. etapp) 
        Keskmise keerukusega võtted (3p/võte):
            Andmete surumine (st. data push)
            Pangalingi kasutamine
            Autentimine (Facebook, Google Account, Live Id, OpenId, LDAP/Kerberos, ...)
            AJAX kasutamine
            Veebilehel sisu esitamine kaardil
            Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
            XML-põhiste keelte kooskasutus (HTML laiendamine teiste keeltega kasutades nimeruume elementide, töötlusjuhiste ja atribuutide eristamiseks)
            mitmekeelne kasutajaliides
            Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
            Prototüüp (tähtajaline, 1. etapp) 
        Keerukamad võtted (6p/võte)
            Autentimine (ID-kaart)
            Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?) (tähtajaline, 6. etapp)
            Automaattestid (tähtajaline, 6. etapp)
            Jõudlustestid (tähtajaline, 6. etapp)
            Rakenduse ülesseadmine testkeskkonda (tähtajaline, 2. etapp)
            Projektiplaan (tähtajaline, 2. etapp) 
    Funktsionaalsus (kokku 5p)
        Funktsionaalsusest realiseeritud järgmine 20% (punktid ei kahane ajas) 


Jooksvalt ehk alates teisest etapist iga esitatud vahetulemuse puhul kontrollitavad (kokku 72 punkti):
    (X)HTML kehtivus (2p/etapp)
    CSS kehtivus (2p/etapp)
    Kujundus, sisu ja loogika on eraldatud (CSS, HTML, Javascript, server-side code, andmebaas) (2p/etapp)
    Vastavus WCAG 2.0 standardile:
        Tase A (0,5p/etapp)
        Tase AA (1p/etapp)
        Tase AAA (2p/etapp) 
    Veebilehitsejate tugi - toetatud veebilehitsejate versioonid peaksid moodustama vähemalt 60% veebilehitsejate levikust töölaual ja mobiilsetes seadmetes (1p/etapp)
        Pooled punktid saab kui toeatate vähemalt 2 enimlevinumast 10-st töölauaveebilehitsejate versioonist ja 1 enimlevinud 5st mobiillsete veebilehitsejate versioonist. 
    Aknasuuruste tugi (1p/etapp)
        Täispunktide saamiseks peab olema veebilehe kujundus dünaamiliselt kohanduv (testime ka http://browsershots.org/)
        Pooled punktid saab kui on toetatud järgmised ekraanisuurused (8 enimlevinud ekraanisuurust veebi kasutamisek kasutatavatel seadmetel):
            1366x768
            1024x768
            1280x800
            768x1024
            1280x1024
            1920x1080
            1440x900
            320x480 
    Heade praktikate järgimine (3p/etapp)
        Veebilehitseja edasi-tagasi nuppude tugi (ka Javascriptiga uuendatud lehtede korral)
        Infoturbe heade praktikate järgimine
            Paroole ei tohi olla koodihoidlas
            SQL päringud on parametriseeritud
            XSS tõrje 
        SQL päringute head praktikad
            Rakendus ei teosta INSERT ega UPDATE päringuid (protseduuride kasutamine andmete muutmiseks)
            Rakendus ei teosta SELECT päringuid mittekonstantsetel tabelitel (vaadete kasutamine andmete pärimiseks) 
        POST, GET, PUT, HEAD jt. käskude korrektne kasutamine
        URI-de korrektne kasutamine
        Põhifunktsionaalsus (st. kõik, mis ei ole mugavusfunktsionaalsus) töötab ka Javascriptita (käitumine võib erineda javascripti toe korral käitumisest)
        Reaktiivsete/kohanduvate veebipraktikate järgimine
            suhtühikute kasutamine absoluutsete asemel (st. mõõtude puhul absoluutühikuid kasutatakse vaid piltide ja muu rastergraafika juures, mujal on kasutuses suhtühikud)
            Aknalaiusega arvestav CSS (veebilehe sisu ümber paigutamine veebilehitseja akna laiust arvestdes) 
        Koodi dokumenteerimine 


