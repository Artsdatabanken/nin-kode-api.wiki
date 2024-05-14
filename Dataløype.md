## Dataløype
### Skisse  
![NiN30_dataflyt drawio](https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/075d2b5e-6ece-4029-8d18-edf10315df8c)  
<a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/075d2b5e-6ece-4029-8d18-edf10315df8c" target="_blank">:mag: Større bilde</a>  

#### Forklaring
a) :   
* Nytt master regneark hentet fra fellesområde på teams.( <a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/6de15d95-2a50-4338-b7e1-e772a47d146c" target="_blank">Bilde</a> ) 
* Dokumentet _CSV_produksjon/inn_data/endringslogg.csv_ oppdateres med relevante endringer.  

b) :
* Notebook nin3csv.ipynb kjøres for å produsere nytt sett med csv-filer.
* Forrige sett med csv-filer blir zippet ned og flyttes til mappen _CSV_produksjon/archive_

c - d) : 
* csv-filene kopieres manuelt over til .net prosjektet 
(<a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/c46d7721-9352-4eef-984c-02b0d1c8d1be">Bilde</a>)

e) :
* I Visual studio, kjør testene i prosjektet NiN3.Tests og undersøk evt. tester som feiler.
* - Det vil i tillegg bli produsert en logg-fil i katalogen _C:\temp\_ som viser evt. feil og mangler. 
* Etter at tester ser ok ut, start konsollapplikasjonen, NiN3.Console. 
* Kjøre kommandoen "wipe" for å opprette DB på ny med nye data.
  (Det er foreløpig ikke implementert støtte for å legge en høyere versjon på den forrige)
* Kjør deretter kommandoen "makeDB" for å bygge ny databasefil.

f) : 
* Det vil bli opprettet en midlertidig database-fil på stien _C:\temp\nin3kodeapi.db_
* I samme katalog (_C:\temp\_) blir det opprettet en logg fra oppretting av databasen (timestamp som suffix i filnavn)  
  hvor evt. feil og mangler blir logget.(<a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/15a0dd94-8273-4bf9-812a-27684a5a6b09" target="_blank">Bilde</a>)



g) : 
* Med NiN3.Console kjør kommandoen _"copy"_ 
* (Ny databasefil kopieres over til web-prosjektet ( <a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/8dfe8a96-ef08-40fc-a1ad-bf0f17771b0c" target="_blank">Bilde</a>) )


h, i) : 
Opprettelse av Excel-rapport, csvbuilder:  
* Sørg for at siste utgave av database filen ligger under _3_0_excel\db_
* Åpne notebook _3_0_excel\OpprettExcel.ipynb_ og klikk i øverste kodeblokk og kjør denne med Ctrl+Enter ( <a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/e0aadbdc-8ac6-4ba1-b7cf-4d0f4cf185f4" target="_blank">Bilde</a>) )
* Ny rapport fil blir generert, filsti: _3_0_excel\ut\api\nin3_0.xlsx_


j, k) : 
* Kopier rapportfilen fra forrige til .Net webprosjektet _NinKode.WebApi\report_data\3_0\nin3_0.xlsx_( <a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/cf42ce4f-bf78-45af-8e7a-a4572ae45eba" target="_blank"> Bilde</a>) 
* Deploy med commit og push (branch staging går til staging, master går til prod)

  
