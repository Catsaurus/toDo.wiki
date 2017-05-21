Welcome to the toDo wiki!

Meie projekt kujutab endast toDo'de lehte, kus endale seatud ülesandeid tehes on võimalik punkte teenida ja kui midagi tegemata jätta, kaotab kasutaja punkte. Punktide eest saab endale nunnusid loomi osta ja kui palju punkte kaotada võib loom nohusse või palavikku jääda.
### 1. Etapp - 26.01 (Punkte saadud 10)
Esitatud:
* Koodirepositoorium (See sama githubi repo) 
* [Prototüüp](https://github.com/Catsaurus/toDo/wiki/Protot%C3%BC%C3%BCp)
* [Projektiplaan](https://github.com/Catsaurus/toDo/wiki/Projektiplaan)

### 2. Etapp - 12.03 (Punkte saadud 35)

* [Rakenduse ülesseadmine teskkeskkonda](http://todo.cs.ut.ee/) (võte 3.5)
* [Veebilehel sisu esitamine kaardil](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/Map.js#L4-L19) (võte 2.5)
* Andmete salvestamine andmebaasi [protseduur](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L34-L39) ja [kood, mis seda kasutab](https://github.com/Catsaurus/toDo/blob/master/application/models/Task_model.php#L20) (võte 1.1)
* Andmebaasi andmete esitamine [sql](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L62-L72) ja [kasutus](https://github.com/Catsaurus/toDo/blob/master/application/models/Task_model.php#L52-L54) (võte 1.2)
* [Autentimine (Facebook)](https://github.com/Catsaurus/toDo/blob/master/application/controllers/Login.php#L59-L91) ja [uue fb kasutaja lisamine](https://github.com/Catsaurus/toDo/blob/master/application/models/User_model.php#L17-L23) (võte 2.3)
* [AJAX kasutamine](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/custom.js#L6-L30) (võte 2.4)
* [Meldimise järel näidatakse lehte, millele kasutaja soovis minna](https://github.com/Catsaurus/toDo/blob/master/application/controllers/Login.php#L39-L45) (võte 1.8)
* [Autoriseerimine](https://github.com/Catsaurus/toDo/blob/master/application/controllers/Tasks.php#L7-L15) (ainult meldinutele kättesaadav funktsionaalsus ja sisu) (võte 2.9)

Funktsionaalsused
 * Register - võimaldab uut kasutajat registreerida
 * Log in - võimaldab andmebaasiga kontrollida kasutajat ja ta sisse logida
 * Show tasks: - kuvab tänaseks/selleks nädalaks/edaspidiseks seatud toDo'sid
 * Add new task - toDO'de lisamine andmebaasi

### 3. Etapp - 26.03 (Punkte saadud 25.5)

 * [Interaktiivne ehk rakendusesisene abiinfo](https://github.com/Catsaurus/toDo/blob/master/application/views/pages/tasks.php#L10-L13) (võte 1.6)
 * Mitmekeelne kasutajaliides (võte 2.8) [Vahetamine](https://github.com/Catsaurus/toDo/blob/master/application/controllers/LanguageSwitcher.php), [laadimine](https://github.com/Catsaurus/toDo/blob/master/application/hooks/LanguageLoader.php) ja [nupud](https://github.com/Catsaurus/toDo/blob/master/application/views/templates/footer.php#L30-L33)
 * Agregeeritud andmete esitamine: [SQL](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L211-L225), [andmebaasist kutsumine](https://github.com/Catsaurus/toDo/blob/master/application/models/Task_model.php#L86-L97), [controller](https://github.com/Catsaurus/toDo/blob/master/application/controllers/Tasks.php#L92-L102) ja [lehel kasutamine](https://github.com/Catsaurus/toDo/blob/master/application/views/pages/tasks.php#L16) (võte 1.3)
* [Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/custom.js) (võte 1.4)
 * Ajax viited ([bookmarks](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/custom.js#L16-L36)) (võte 1.7)
 * Osa funktsionaalsust töötab ilma internetiühenduseta: [javascript](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/custom.js#L95-L127) (võte 2.6)

Funktsionaalsused
 * Settings (emaili ja passwordi muutmine)
 * Pets table in database

### 4. Etapp - 09.04 (Punkte saadud 28)
 * [Andmete surumine](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/longPolling.js) (võte 2.1)
 * [Leheosade hilisem laadimine](https://github.com/Catsaurus/toDo/blob/master/asset/javascript/PetLoader.js#L2-L37) (võte 1.5)
 * Autentimine ID kaardiga: [video kasutusest](https://drive.google.com/file/d/0B0JYIbIVm4auYVJfczdwY0hsNzQ/view?usp=sharing), [entrypoint](https://github.com/Catsaurus/toDo/blob/master/idlogin/index.php) ja [controller](https://github.com/Catsaurus/toDo/blob/master/application/controllers/IdLogin.php) (võte 3.1)
 * [Pangalink](https://github.com/Catsaurus/toDo/commit/ac70b3738c16edda1b2076589bceff2bb9605ba3) (võte 2.2)
 * [XML-põhiste keelte kooskasutus](https://github.com/Catsaurus/toDo/commit/50c72af7d1f358c6b546632fdee1c490320f3fa1) (võte 2.7)

Funktsionaalsused
 * Võimalik kustutada oma konto
 * Sitemap
 * Parooli vahetamisel vana parooli kontroll ja uue parooli kahekordne sisestamine
 * Võimalik valida endale tegelane

### 5. Etapp - 23.04 (Punkte saadud 15.8)
 * [CDN failide test](https://github.com/Catsaurus/toDo/commit/73a8f23eea6f3c4da23f2d32598d630ecc67f711) (võte 1.9)

Funktsionaalsused
 * Tänaste ülesannete hulgas kuvab ka eelnevalt lisatud korduvaid ülesandeid
 * Punktide arvutamine: 2p tänase ülesande, 3p järgneva nädala ülesande, 4p kaugema tuleviku ülesande eest. Varem tegemata jäetud ülesande eest 1p. Iga möödunud tähtajaga ülesande eest kord ööpäevas -5p.
 * Ülesannete kustutamine

### 6. Etapp - 07.05
 * Automaattestide [kood](https://github.com/Catsaurus/toDo/tree/master/tests) ja [tulemus](https://github.com/Catsaurus/toDo/wiki/Automaattestid) (võte 3.3)
 * [Optimeerimine](https://github.com/Catsaurus/toDo/wiki/Optimeerimine) (võte 3.2)
 * [Jõudlustestid](https://github.com/Catsaurus/toDo/wiki/J%C3%B5udlustestid) (võte 3.4)

Funktsionaalsused
* Punktid mõjutavad looma olemasolekut
* Punkte visualiseerib progress bar

### 7. Etapp - 21.05

Bugid
 * Andmebaasis user_pets tabelis polnud enne pets funktsionaalsuse lisamist tehtud kasutajatel main pet'i. See tähendab, et rakenduses Pets/Loomad lehel polnud enda loomade all ühtegi või vähem, kui vaja. Lahenduseks lisasime need andmebaasi [SQL query'ga.](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L549-L552)
 * Andmebaasis user_pets tabelis olid kasutajad, keda enam ei eksisteeri. Lahenduseks eemaldasime tabelist olematud kasutajad. Selleks [leidsime vastavad id'd](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L555-L559) ja [kustutasime](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L561) need. Lisasime ka [deleteUser](https://github.com/Catsaurus/toDo/blob/master/application/database_structure.sql#L539-L544) protseduurile rea, et seda tulevikus ei juhtuks.
* About lehel jääb nüüd footer alati lehe alaosasse.[commit](https://github.com/Catsaurus/toDo/commit/da11888ce3a8f68bd92033a281b785b0eaad350f)