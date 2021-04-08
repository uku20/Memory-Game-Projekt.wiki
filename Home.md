[//]: <> (Markdowni süntaksist: https://www.markdownguide.org/basic-syntax/)

# Memoriin  
Uku Zingel, Mariliis Kütt  
Objektorienteeritud programmeerimine  
I rühmatöö  

## Programmist
Tegu on klassikalise _memory_ mänguga ehk mängulaualt paaride otsimisega virtuaalsel kujul läbi kasutajaga suhtlemise. See tähendab, et mängija valikul luuakse mängulaud (kas 4x4 või 6x6) ning igal käigul peab kasutaja sisestama kahe kaardi koordinaadid (laua rea ja veeru numbrid). Programm kuvab jooksvalt informatsiooni mängus toimuvast – kas leiti sobituv paar elemente või mitte. Viimasel juhul peidetakse pakutud kaardid uuesti ära. Mäng lõpeb, kui mängulaualt on leitud kõik elemendipaarid, viimaseks väljundiks on kasutaja kogutud punktiskoor.
  
**Lühidalt programmi toimimisest.** Mängulaud on üles ehitatud kahemõõtmelise massiivina, mille elementideks on erinevad tähepaarid. Tähtede otsimine toimib läbi kasutaja korduva sisestuse, kasutades selleks klassi _Scanner_ isendit. Mängu seis muutub vastavalt kahe massiivi elemendipaaride võrdlusele - üks neist on mõeldud olema mängulaua "kate", mida kasutajale kuvada, ning teine on tähepaaride massiiv sellisel kujul, nagu see mängu alguses juhuslikult täideti.

## Klasside kirjeldus  

* **Mänguväli.java**. Eesmärk on luua kaks mängulauda, üks, mis on nii-öelda tühjas seisundis, kus kõik elemendid on "#", ja teine, mis täidetakse sümbolite paaridega. Meetod geneeriKate() loob niinimetatud tühja mängulaua ja meetod täidaLaud() teeb mängulaua, mis on täidetud. Lisaks on veel meetodid väljastaMängulaud(), mis väljastab etteantud mängulaua ja meetod valiKaks(), mis asendab etteantud indeksitel oleva tühja mängulaua elemendi täidetud mängulaua elemendiga ja mis lõpuks tagastab selle elemendi. Peamised isendiväljad on laua suuruse ja mängulaua massiivi hoidmiseks.
   
*  **Mängujuht.java**. Eesmärk on kasutajaga suhtlemine. Mängujuht juhatab mängu sisse lühikese kasutusjuhisega (meetod juhataSisse()). Peamised meetodid on alusta(), mis küsib kasutajalt, mis mõõtmetes mängulauda ta soovib. Meetod küsiKaarti() küsib kasutajalt, millist mängulaua kaarti ta tahaks ümber pöörata, seda läbi x- ja y-koordinaadi. Meetod võiduRaport() teavitab peale mängu lõppu kasutajat tema tulemusest. Mängujuhi isendiväljades hoitakse informatsiooni kasutaja sisestatud lauamõõtmest ning pakutud kaartide koordinaatidest.

* **Peaklass.java**. Eesmärk on mängu enda toimimine, sidudes teise kahe klassi meetodeid. Lisaks on klass ootaSekundeid(), mis paneb programmi etteantud ajaks ootama. Peameetodis luuakse esimesena Mängujuhi isend, mille abil kasutaja suhelda, Mängujuht alustab mängu. Seejärel luuakse vastavalt kasutaja sisendile Mänguvälja isend, et genereerida uus mängulaud ja selle kate. Võetakse kasutusele paar abimuutujat, näiteks skoori ja laualt leitud paaride arvu salvestamiseks. Seni, kui laualt leitud paaride arv pole veel jõudnud kõikide õigete paaride arvuni, küsitakse kasutajalt koordinaatide sisestamist. Igal käigul toimub täidetud mängulaua ja kasutajale kuvatava laua elementide võrdlus vastavalt sisestatud koordinaatidele. Kui õigete paaride arvuni on jõutud, kuvatakse viimast korda täielik mängulaud ja Mängujuht väljastab lõppskoori.

## Protsess
1. **Ideeloome**. Autorid jõudsid järeldusele, et projekt peab olema piisavalt jõukohane antud ajavahemikus teostamiseks ja olema võimalusel ka edasiarendatav teise rühmatööna. Valiti mängulisem plaan, mis kataks vajalikud rühmatöö nõudmised.  
2. **Algse mängulaua loomine**. Esimesena oli vaja paika panna, mis loogikaga genereeritakse juhuslik mängulaud. Sündis esimene klass - Mänguväli.
3. **Kasutajaga suhtlemine**. Edasi tuli mõelda, mis vahendit hakatakse kasutama korduva sisendi saamiseks. Tundus mõistlik luua eraldi klass, mille meetodites küsida erinevat sisendit vastavalt mängu etapile. Sellesse klassi võib suhtuda kui eestvedajasse, kes aitab mängida ning astub kasutajaga omamoodi dialoogi. Klassi nimeks sai Mängujuht.
4. **Põhiprogrammi katsetused**. Jõuti punktini, kus oli aeg memoriini erinevad osad omavahel siduda - peaklassis hakkasid koos töötama kasutaja, mängulaud ja mängujuht. Siin etapis oli palju vigade parandust, sest peaaaegu kõik potentsiaalsed murekohad ilmnesid nüüd nende erinevate osade suhtluses. Mängu protsess saadi pärast mitmeid katsetusi paika, laua suurus oli esialgu staatiline ning mängujuhi poolne väljastus lihtsakoeline.
5. **Täiendused, silumine**. Mängu toimine oli nüüd üldjoontes paigas. Täiendusena lisati kasutajale võimalus valida kahe mängulaua suuruse vahel, mängujuhi väljastust muudeti kirjeldavamaks. Tegeleti erijuhtude ja mängu tempo analüüsiga.
6. **Dokumentatsioon, kommenteerimine**. Kirjutati valmis projekti kirjeldus ja viimase lihvina lisati programmile kommentaarid.

## Liikmete panus
* **Uku** - töötas peaasjalikult mängulaua tööloogika ehitamise ja selle katsetamise alal. Uku tegi valmis esimese versiooni klassist Mänguväli, mis jäi suures pildis muutumatuks töö lõpuni. Lisaks oli tema ülesanne välja mõelda, kuidas peaks korduv sisendi küsimine toimima peaklassis. Kokkuvõtlikult oli tegev protsessi igas osas, põhiliselt etappides 2, 4, 5 ja 6.   
**Loodud klassid/meetodid:** Mänguväli.java, klassis Peaklass.java meetod _ootaSekundeid_ ning peameetodi põhiline töö (_while_-tsükkel), täiendas klassi Mängujuht vajalikuga (nt _get_- ja _set_-meetodid)  
**Ajakulu:** orienteeruvalt 10 tundi  

* **Mariliis** - pakkus välja projekti idee, vastutas kasutajaga suhtlemise ning ekraanile väljastuse eest. Täiendas klassi Mänguväli nii, et kasutatud muutujad oleksid esitatud isendiväljadena, lisas konstruktori ja _get_-meetodid ning kogus osa klassi tööst kokku meetodisse _genereeriKate_. Jättes välja protsessi etapi 2, oli samuti tegev igas astmes, põhitöö etappides 3, 5, 6.  
**Loodud klassid/meetodid:** Mängujuht.java ja selle meetodid, täiendused teistes klassides  
**Ajakulu:** samuti ligikaudselt 10 tundi  

## Mured/rõõmud
* Teadmise võrra targem: memoriin pole päris see mäng, mida võiks mängida programmeerimiskeskkonna väljundaknas. Graafilise kasutajaliidesega mõned probleemid oleks jäänud ilmnemata (idee edasiarenduseks).
* Pole veel põhjalikult kokku puutunud erindite käsitlusega Javas, mistõttu mõned erijuhud jäid ilmselt veel läbi vaatamata/lahendamata.
* Töö lõpuks valmis tore mäng, mida oli hea näha toimimas nii nagu planeeritud.

## Hinnang tööle
* **Programmi lõppseis.** Mäng toimib, suuresti küll eeldusel, et kasutaja toimib vastavalt juhendile, ent siiski said lahendatud mitmed olukorrad, kus esines tõrkeid. Programm pole liialt keeruline ja käsitleb kasutajaskonnale juba tuttavat kontseptsiooni. Idee poolest sobib peaaegu et igas vanuses inimestele katsetamiseks.
* **Objektorienteeritus.** Saadi hakkama mitme klassi loomisega, võib-olla oleks pidanud veelgi rohkem keskenduma objektidele ning looma lisaklasse/erinevaid komponente mängule. Mõned Java vahendid jäid kasutamata, näiteks liidesed ja alamklassid.
* **Koostöö.** Märkimisväärseid probleeme ei ilmnenud, murekohad said üheskoos lahendatud ja uued muudatused kiirelt tagasisidestatud.  

## Testimine, näidisprogramm
Näited probleemsetest olukordadest:
* Sisestatakse rea ja veeru number, programm mõistab neid kui indekseid - parandatud nii, et kasutaja sisestusest lahutatakse -1
* Kasutaja leiab õige tähepaari. Järgmisel korral võib ta koordinaatideks pakkuda juba leitud paari koordinaadid - selline olukord pole enam lubatud, kattest saab valida ainult elemente, mis pole tähed
* Sobivad laua mõõdud on 4 ja 6. Kui sisestatakse midagi muud, lõpeb mäng veateatega - kontrollitakse sisendväärtust karmimalt, nüüd küsitakse mõõtu seni, kuni sisestatakse lubatud täisarvud
* Mängule tekitati skoor. Algselt nii, et iga õige lisab skoorile +5, vale -3 - liiga karm hinnang, esimesed punktid lisanduvad nüüd alles siis, kui arvatakse midagi õigesti, punktide jaotus on rohkem proportsioonis laua suurusega


 
