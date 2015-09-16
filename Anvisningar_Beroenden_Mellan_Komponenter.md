



# Inneh�ll 

* Inneh�ll 
* Introduktion 
* Beroenden inom och mellan verksamhetskomponenter 
 * Maven relationer mellan byggfiler 
  * Versionerad relation med arv (barn pekar ut f�r�lder) 
  * Filssystemsrelation (f�r�lder pekar ut barn) 
 * Byggrelationer inom en verksamhetskomponent 
 * Versionering av en verksamhetskomponent med Maven 
 * SNAPSHOT-versioner och kontinuerlig integration 
  * Anv�ndning 
  * �versikt av milj�n 
 * Publicera stabila versioner till Maven remote repository 
# Introduktion 
H�r beskrivs hur beroenden inom och mellan verksamhetskomponenter fungerar och hur detta underst�ds av byggsystemet. 

# Beroenden inom och mellan verksamhetskomponenter  
F�rutsatt att man har tv� verksamhetskomponenter inom ett system, _Processkomponent 1_ och _Entitetskomponent 1_, s� skulle Processkomponent 1 kunna ha ett bereonde till Entitetskomponent 1 s� h�r: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_Verksamhetskomponenter.png)

Beroendet kan t ex best� i att Processkomponent 1 �teranv�nder en webbdialog fr�n Entitetskomponent 1: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_KompWebBeroende.png)

P� designniv� skulle de interna beroendena inom resp verksamhetskomponent samt de externa beroendena fr�n den ena komponenten till den andra d� se ut s�h�r: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_KompWebBeroendeDesign.png)

Ovanst�ende illstration visar att applikationen _Gui Ear_ �r beroende av modulen _Web_ som i sin tur �r beroende av kompositen _Web Comp_ som i sin tur �r beroende av b�de _Svc_ och _Types_, allt inom processkomponenten. Dessutom har _Web Comp_ i processkomponenten ett beroende till en annan _Web Comp_ i entitetskomponenten. Maven-m�ssigt inneb�r alla beroenden att byggfilerna (`pom.xml`) i respektive applikation/modul/komposit har en dependency till motst�ende applikation/modul/komposit. 


Ett annat typ av beroende �r n�r komponenttj�nster exponerade i en verksamhetskomponent �teranv�nds i en annan. Nedanst�ende bild illustrerar att Processkomponent 2 �teranv�nder/anropar en komponenttj�nst fr�n Entitetskomponent 2: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_KompSvcBeroende.png)

P� designniv� skulle de interna beroendena inom resp verksamhetskomponent samt de externa beroendena fr�n den ena komponenten till den andra d� se ut s�h�r: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_KompSvcBeroendeDesign.png)

Ovanst�ende illstration visar att applikationen _Gui Ear_ �r beroende av modulen _Web_ som i sin tur �r beroende av kompositen _Web Comp_ som i sin tur �r beroende av b�de _Svc_ och _Types_, allt inom processkomponenten. Dessutom har _Web Comp_ i processkomponenten ett beroende till en komponenttj�nst i _Svc_ i entitetskomponenten. Maven-m�ssigt inneb�r alla beroenden att byggfilerna (`pom.xml`) i respektive applikation/modul/komposit har en dependency till motst�ende applikation/modul/komposit. 

Kommunikationen mellan verksamhetskomponenterna (dvs n�r web-comp i processkomponent 2 anropar en tj�nst i svc-lagret i entitetskomponent 2) best�r normalt i ett java-anrop, men om verksamhetskomponenterna �r deployade p� olika maskiner kr�vs n�gon form av distribuerad kommunikation, t ex i form av web service-anrop eller n�gon annan typ av remote kommunikation. 


## Maven relationer mellan byggfiler 
Det �r viktigt att f�rst� hur Maven anv�nder f�r�ldra-barn relationer mellan byggfiler (`pom.xml`) och hur det p�verkar versioneringen. Det finns tv� typer av beroenden som beskrivs h�r.

### Versionerad relation med arv (barn pekar ut f�r�lder) 
I den h�r relationen pekar barnet ut f�r�ldern via Maven repositoriet. F�r�ldern kvalificeras med namn och version. Den h�r relationen �r allts� inte via filsystemet (f�r anv�ndare med erfarenhet fr�n Maven 1: detta skiljer sig kraftigt i version 2 av Maven kontra tidigare version).

I den h�r relationen �rver barnet egenskaper fr�n f�r�ldern.

Det �r mycket viktigt att versionerna �verensst�mmer. Uppgraderas versionen p� f�r�ldern s� m�ste �ven barnets byggfil uppgraderas med den nya f�r�ldra-versionen.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_VersionForalderOchBarn.png)

### Filssystemsrelation (f�r�lder pekar ut barn) 
I den h�r relationen pekar f�r�ldern ut barnet med en relativ s�kv�g p� filsystemet.
Relationen �r inte versionerad och det enda syftet med den �r att kunna bygga underliggande projekt med en �verordnad byggfil.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_FilsystemrelationForalderTillBarn.png)

## Byggrelationer inom en verksamhetskomponent 
En verksamhetskomponents byggfil (den `pom.xml` som ligger direkt i komponentens katalog i filsystemet) ska bygga alla underliggande delar direkt (inte via mellanliggande byggfiler med _packaging type_ satt till _pom_). Anledningen �r att f�renkla versionering genom att ha s� f� versionerade beroenden som m�jligt.
## Versionering av en verksamhetskomponent med Maven 
En verksamhetskomponent versioneras alltid som en enhet vilket inneb�r att de ing�ende delarnas pom.xml inte definierar n�got eget `<version>` element utan �rver versionen fr�n verksamhetskomponentens pom.xml.
Se [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc ) f�r mer om versionering.
## SNAPSHOT-versioner och kontinuerlig integration 
### Anv�ndning 
F�r att slippa bygga hela systemet varje g�ng under utveckling/testfas s� g�r det att bygga p� den niv� som �r intressant f�r tillf�llet (d�r �ndringar sker). I det l�get kommer beroenden att l�sas upp mot Maven repositoriet och i de fall de inte finns d�r (eller �r f�r gamla baserade p� SNAPSHOT-uppdateringsfrekvens) s� kommer beroendena l�sas upp mot ett Maven remote-repository.

Det Maven remote-repository som anv�nds �r det som populeras av den kontinuerliga integrationsprocessen (se !Anvisningar_Kontinuerlig_Integration.doc). Det repositoriet inneh�ller SNAPSHOT-artefakter byggda p� den senast incheckade kodbasen i versionshanteringssystemet (med en liten eftersl�pning < ca 15min).

### �versikt av milj�n 
Det h�r �r en �versikt av det som beskrevs i f�reg�ende avsnitt.
Scenario:
  * "Utvecklare 1" g�r en f�r�ndring i en komponent som "Utvecklare 2" �r beroende av och checkar in sin �ndring i versionshanteringssystemet.
  * Den kontinuerliga integrationsprocessen uppt�cker f�r�ndringen (med en liten f�rdr�jning), bygger p� systemniv� och publicerar artefakterna i ett Maven-repository med remote-access. Notera: enbart SNAPSHOT-artefakter publiceras p� det h�r viset, stabila versioner publiceras inte av den kontinuerliga integrationsprocessen, det �r ett manuellt arbete.
  * "Utvecklare 2" bygger sin komponent som �r beroende av den som "Utvecklare 1" �ndrade. Beroendet l�ses upp mot Maven remote-repositoryt och "Utvecklare 2" f�r med den senaste kodbasen utan att beh�va bygga alla komponenter som det finns beroenden till.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Beroenden_Komponenter_OversiktByggprocess.png)


## Publicera stabila versioner till Maven remote repository 
Detta �r en del av konfigurationshantering och beskrivs d�rf�r i dokumentet [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc ).
