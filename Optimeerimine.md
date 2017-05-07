Kasutasime päringute arvu ja mahu piiramiseks online keskkonda Pingdom. https://tools.pingdom.com/
Testid jooksutati esialgu pealehel enne sisse logimist (todo.cs.ut.ee), esialgsed tulemused:

![enne](https://raw.githubusercontent.com/Catsaurus/toDo/master/wikipics/before1.png)


![enne2](https://raw.githubusercontent.com/Catsaurus/toDo/master/wikipics/before2.png)


Laadimisaeg varieerus +-0.4 sekundit erinevatel jooksutamistel, sel pildil on üks madalamaid

"Avoid bad requests" probleem (C hindega, keskel) oli väike bugi, kus svg faili oli kohalik path sisse jäänud. [fix](https://github.com/Catsaurus/toDo/commit/17ac961a920c4b52fa92b5cd16f05ae9ede6f890#diff-7a26fbe7135d36ccb8005285aee23cb3)

Pingdomi soovitused:
 * Leverage browser caching - lisada kehtivuse tähtaeg vahemälus olevatele failidele. 
 * Combine external Javascript
 * Specify a Vary: Accept-Encoding header
 * Combine external CSS

Tehtud lahendused:
 * Vahemälus olevatele failidele panime tähtajad [järgmiselt](https://github.com/Catsaurus/toDo/blob/master/asset/.htaccess#L1-L12):
   * pildifailidele üks nädal
   * muudele failidele, kaasa arvatud .css ja .js failid, üks päev

 Pingdom soovitas siin panna kõigele vähemalt üks nädal, aga kuna plaanis on veel rakenduses muudatusi läbi viia, otsustasime panna lühema aja, et kasutaja ei peaks ootama tervet nädalat, kuni uus versioon kasutatavaks muutub, kui tal vahemälus teine on. Selle tõttu jäi ka selle osa tulemus nõrgemaks ja tõmbas üldist skoori alla. Kui rakendus saab arendusjärgust välja, võib sinna panna pikema ajavahemiku, sest muudatusi ei teki nii tihti.
 * Ühendasime CSS ja Javascripti failid (mis ei ole raamistikust) kokku üheks [failiks](https://github.com/Catsaurus/toDo/blob/17ac961a920c4b52fa92b5cd16f05ae9ede6f890/asset/javascript/custom.js#L202-L321) Suuremas projektis on hea, kui need on eraldi failides, et struktuur oleks selge ja arendajatele loogiline. Siis hiljem võiks need mingi bundleriga ühendada enne üles laadimist. Kuna meil on nii väike projekt, siis otsustsime need lihtsalt ühte faili kokku panna.
 * Lisasime .htaccess faili [Vary: Accept-Encoding mooduli](https://github.com/Catsaurus/toDo/blob/master/asset/.htaccess#L14-L18)


Tulemused pärast muudatusi:

![pärast](https://raw.githubusercontent.com/Catsaurus/toDo/master/wikipics/after1.png)

![pärast2](https://raw.githubusercontent.com/Catsaurus/toDo/master/wikipics/after2.png)


Seejärel jooksutasime pingdomit ka todo.cs.ut.ee/index.php/tasks lehel. Selleks tegime väikse hacki, login lehe algul, kus kontrollisime, kas path sisaldab "testlogin=1" ja siis logisime kasutaja automaatselt selleks tehtud testkasutajasse sisse. Hiljem eemaldasime selle koodi, kuna see on turvaauk.
Ka tasks leht oli pärast muudatusi üpris hea optimeeringuga ja uusi muudatusi vaja teha polnud.
 * Leverage browser caching jäi nimelt sellele kujule, kuna arendusjärgus teeme vahepeal muudatusi tihemini kui kord nädalas
 * Remove query strings from static resources on Facebookiga seotud ja pole meie projekti osade kohta
 * Serve static content from a cookieless domain soovib, et kaotaksime ära küpsised.

Tulemus tasks lehel:

![pärast3](https://raw.githubusercontent.com/Catsaurus/toDo/master/wikipics/after3.png)