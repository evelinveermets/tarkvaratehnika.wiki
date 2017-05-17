## Mis seisust me alustasime seda iteratsiooni ja mis olid eesmärgid?
Kolmandat iteratsiooni alustades oli meil olemas töötav tehniline stack, ühendus andmebaasiga, suur osa backendist ja backend oli frontendiga ka ühendatud. Veebilehele oli võimalik kasutajat registreerida ning sisse ja välja logida, seejuures treenerite andmed, küsimustikud ja hinnakiri olid hard coded, mitte ei tulnud andmebaasist.

Eesmärgiks oli lõpetada 2. iteratsioonis tegemata jäänud töö:
- küsimustiku andmete salvestamine,
- kliendil oma sisestatud tellimuse andmete vaatamine,
- treenerile täidetud küsimustike ja klientide nimekirja kuvamine,
- anda treenerile võimalus koostatud kava keskkonda üles laadida ja kliendil antud kava vaadata,
- registreerimisel veasõnumite kuvamine (parooli vastavuse kontroll, juba olemasoleva e-mailiga registreerides tuleb kasutajale nähtav veateade, reeglitega nõustumise kontroll),
- arve tasumise registreerimine manuaalselt.

## Mis tegelikult valmis sai? Mis jäi tegemata?
Saime tehtud peaaegu kõik, mida olime 2. iteratsiooni lõpus eesmärgiks seadnud ehk:
- küsimused tulevad andmebaasist, mitte ei ole hard coded, ja küsimuste vastused salvestuvad andmebaasi
- klient saab "Minu konto" all vaadata enda esitatud tellimusi
- treener näeb nimekirja klientidest, kes on talle tellimuse esitanud ja näeb nende esitatud vastuseid
- treener saab koostatud kava URLi veebilehele üles laadida ja klient saab selle kava linki vaadata
- kui klient on kava eest tasunud, märgib veebilehe haldur selle manuaalselt andmebaasi ja see kuvatakse treenerile. Kui kava eest on tasumata, on tellija real maksmise aeg "Ei ole makstud".

Lisaks lisasime näidiskavadega tutvumise võimaluse galeriina ja lehele "Treenerid" tulevad treenerite andmed ja lehele "Telli kava" tuleb hinnakiri andmebaasist, mitte ei ole need staatiliselt lehele kirjutatud. 


Kuna põhirõhk läks backendile ja andmebaasile, siis ei jõudnud me nii palju disaini poolega tegeleda, kui oleks soovinud.
Lisaks vajaks veidi edasist tööd ka kasutaja andmete valideerimine - paroolide, e-mailide jms korrektsuse kontrollimine ning sellekohaste veateadete kuvamine vajadusel.


## Iga liikme iteratsiooni jooksul tehtud töö ning millised probleemid tekkisid?

_**Kristel Merilain:**_
Teises iteratsioonis tegelesin mina galerii ja treeneri sisse ja väljalogimisega. Kuna plaan oli teha treenerile eraldi sisselogimise lehekülg, siis alustasin html ja css lehe tegemisest. Peale seda lisasin sinna leheküljele juurde sisselogimise ja väljalogimise funktsionaalsuse. Kui see oli tehtud siis alustasin galeriiga. Mida ei saanud eelmises iteratsioonis valmis. Kahjuks oli sellega palju muresid, kuna aurelia ei lasknud tavalist html ja js galeriid teha. Proovisin erinevaid variante kuidas teha ja kas on aurelial mingi oma plugin olemas galerii jaoks. Kahjuks seda ma ka internetist ei leidnud. Seega sai tehtud täiesti tavaline basic piltidega galerii lehekülg. 
Minu suurimaks mureks selle projekti juures ongi olnud see, et alguses ei saanud ma aru mis on üldse ja miks on meil vaja aureliat ja spring booti. Samuti ei saanud ma ka aru kuidas neid täpselt ühendada ning materjali nende kohta oli ka internetis üsna vähe.  See saigi oluliseks takistuseks meie projektile, kuna teise iteratsiooni lõpupoole saime alles aurelia ja spring booti paigaldatud. Kui aurelia ja spring said paigaldatud siis läks töö edasi kiiremini juba. Suurimateks muredeks oligi minul aurelia poolepealt, kuna paljusi asju mida tavalises serveris teha oleks saanud(html ja js) ei saanud ma aurelia projektis teha. Kahjuks leidus ka aurelia kohta üsna vähe infot internetis.   



_**Ly Tempel:**_
Selles iteratsioonis tegelesin peamiselt backendiga ja selle front-endiga ühendamisega, samuti tuli jooksvalt täiendada andmebaasitabeleid. Lisasin veebilehele palju uut funktsionaalsust: 

**Kliendi vaates:**
- kliendi avalehele tervitus sellele inimesele, kes on parasjagu sisse logitud; 

- "Minu konto" lehel kliendi esitatud tellimuste kuvamine (mis tootega on tegu, toote maksumus, millal tellimus esitatud, kui tasutud, siis millal, milliselt treenerilt tellitud, link tootele, kui treener on selle toote esitanud); 

- lisasin päringu selle jaoks, et treenerite andmed tuleksid andmebaasist, mitte ei oleks lehele hard coded; 

- hinnakirja puhul samuti, tegin päringu selleks, et tooted ja nende andmed tuleksid andmebaasist; 

- veel sain tehtud küsimuste ankeedi pärimise andmebaasist ja veebilehel kuvamise ning kliendi vastuste salvestamise.

**Treeneri vaates:**
- treeneri vaates on samuti avalehel tervitustekst treenerile, kes parasjagu sisse on logitud ning kavasoovijate arv, kellele ei ole juba kava esitatud; 

- lisaks sain valmis klientide nimekirja (nimi, sünniaeg, toote nimetus, tellimuse esitamise aeg, maksmise aeg, kui see on olemas ja kas kliendile on juba kava esitatud või mitte) pärimise andmebaasist ja selle kuvamise lehel "Tellijad";

- kui treener kliendi nime peale vajutab, suunatakse ta vastuste lehele, kus on näha küsimused ja kliendi vastused nendele küsimustele;

- samuti saab treener vastuste lehel laadida üles kava URL'i, mis kuvatakse seejärel kliendile "Minu konto" all tellimuse juures.

Natuke jõudsin ka veebilehe disaini ja loogilisust parandada, aga see oli pigem teisejärguline.



_**Evelin Veermets:**_ Minu peamiseks ülesanneteks viimases iteratsioonis olid sisselogimisel ja registreerimisel esinevate veateadete kuvamine. Tehes seda varasemalt õpitud valideerimissüsteemi järgi, see paraku ebaõnnestus - põhjuseks aurelia iseärasused. Pärast pika nokitsesmist selle kallal leidsin lõpuks aurelia oma valideerimis funktsioonid, kuid ka nendega esines mitmeid probleeme. Nii selle iteratsiooni kui ka kogu projekti osas olen samal arvamusel, kui Kristel, et aurelia kohta on internetis väga vähe informatsiooni ning ei praktikumides ega loengutes ka neil teemadel ei räägita. 


## Kokkuvõte projekti jooksul tehtud tööst:

Meie projekti puhul kehtib kindlasti ütlus "Alguses ei saa vedama, pärast pidama", sest 1. iteratsioonis jõudsime liiga vähe, 2. iteratsioonis juba rohkem, kuid oleks saanud paremini ja 3. iteratsiooni jaoks jäi eelneva tõttu väga palju tööd, kuid kõik lõppes õnnelikult ja saime oma asjad tehtud ning soovime, et oleks jäänud rohkem aega nö. nice-to-have asjade tegemiseks, et veebilehe kasutamist kasutajasõbralikumaks ja sujuvamaks muuta.

Ka tiimitöö kohta võib öelda, et õppisime oma vigadest ning lõpuks hakkasime palju rohkem Scrumi põhimõtteid järgima - jaotasime ülesandeid paremini omavahel ära ja määrasime kindlaid tähtaegu ja saime iga nädal kokku. Tagantjärgi mõtleme, et oleksime võinud tiimitöö paremaks organiseerimiseks kasutada Trellot. Õppisime projekti tegemise käigus palju ja saime väga palju uusi teadmisi.

## Kuidas saaks teenust veel edasi arendada?
Edasiarendamise võimalusi on palju, kuid kui midagi välja tuua, siis kindlasti tuleks edasi arendada veebilehe disaini, samuti saaks lisada treeneri ja kliendi suhtlemise võimaluse veebikeskkonna kaudu ja oma konto andmetes muudatuste tegemise.