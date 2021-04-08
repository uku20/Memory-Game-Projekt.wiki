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
   
*  **Mängujuht.java**. Eesmärk on kasutajaga suhtlemine. Mängujuht juhatab mängu sisse lühikese kasutusjuhisega (meetod juhataSisse()). Peamised meetodid on alusta(), mis küsib kasutajalt, mis mõõtmetes mängulauda ta soovib. Meetod küsiKaarti() küsib kasutajalt, millist mängulaua kaarti ta tahaks ümber pöörata, seda läbi x- ja y-koordinaadi. Meetod võiduRaport() teavitab peale mängu lõppu kasutajat tema tulemusest. Mängujuhi isendiväljades hoitakse informatsiooni kasutaja sisestatud lauasuurusest ning pakutud kaartide koordinaatidest.

* **Peaklass.java**. Eesmärk on mängu enda toimimine, sidudes teise kahe klassi meetodeid. Lisaks on klass ootaSekundeid(), mis paneb programmi etteantud ajaks ootama. Peameetodis luuakse esimesena Mängujuhi isend, mille abil kasutaja suhelda, Mängujuht alustab mängu. Seejärel luuakse vastavalt kasutaja sisendile Mänguvälja isend, et genereerida uus mängulaud ja selle kate. Võetakse kasutusele paar abimuutujat, näiteks skoori ja laualt leitud paaride arvu salvestamiseks. Seni, kuni laualt leitud paaride arv pole veel jõudnud kõikide õigete paaride arvuni, küsitakse kasutajalt koordinaatide sisestamist. Igal käigul toimub täidetud mängulaua ja kasutajale kuvatava laua elementide võrdlus vastavalt sisestatud koordinaatidele. Kui õigete paaride arvuni on jõutud, kuvatakse viimast korda täielik mängulaud ja Mängujuht väljastab lõppskoori.

## Protsess
1. **Ideeloome**. Autorid jõudsid järeldusele, et projekt peab olema piisavalt jõukohane antud ajavahemikus teostamiseks ja olema võimalusel ka edasiarendatav teise rühmatööna. Valiti mängulisem plaan, mis kataks vajalikud rühmatöö nõudmised.  
2. **Algse mängulaua loomine (Uku)**. Siia võib lause või kahega kirjelduse lisada, aga ei pea
3. --  

## Liikmete panus
* **Uku** - 
* **Mariliis** -  

## Mured/rõõmud

## Hinnang tööle

## Testimine, näidisprogramm

 
