



# Inneh�ll  


* Inneh�ll 
* Introduktion 
* K�llkodstruktur i system och verksamhetskomponenter 
 * Strukturen inom ett system 
 * Strukturen inom en verksamhetskomponent 
  * applications 
  * modules 
   * intsvc 
   * web 
   * portlet 
  * composites 
   * svc 
   * types 
   * webcomp 
   * schema 
  * sql 
 * Paketering av en verksamhetskomponent 
 * Namngivning 
  * Namngivning av system 
  * Namngivning av verksamhetskomponenter 

# Introduktion 

Alla system som bygger p� referensarkitekturen (RA) har en liknande k�llkodsstruktur i filsystemet och CM-systemet (subversion). Strukturen �r direkt kopplad till RA och utg�r grunden f�r en implementation av den. Vissa av kraven p� referensarkitekturen, bland annat kravet p� �teranv�ndbara anv�ndningsfall, har en direkt koppling till strukturen. Den maven-plugin som f�ljer med RA �r beroende av att strukturen ser ut s� som h�r beskrivs och n�mnda plugin anv�nds ocks� f�r att skapa den specifika strukturen. 

H�r beskrivs p� detaljniv�:
  * de ing�ende delarna i k�llkodsstrukturen
  * packeteringen av komponenter (jar, war och ear-filer)

F�r detaljer kring hur byggsystemet, baserat p� Maven, f�rh�ller sig till k�llkodstrukturen, se  [ Anvisningar_Beroenden_Mellan_Komponenter ]  ( Anvisningar_Beroenden_Mellan_Komponenter ) . F�r konkreta exampel p� hur Maven-pluginen anv�nds f�r att generera  RA-system och komponenter, se  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo ) .

# K�llkodstruktur i system och verksamhetskomponenter 

Inneh�ll och anv�ndning av de olika delarna i strukturen beskrivs h�r.

## Strukturen inom ett system 
Varje system inneh�ller en eller flera verksamhetskomponenter. N�r man skapar ett system med maven-pluginen skapas en struktur anpassad till subversion upp. Under systemet finns katalogerna branches, tags och trunk: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Kallkodstruktur_SystemFilstruktur.png)

Under trunk ligger byggfilen `pom.xml` f�r hela systemet samt kataloger f�r respektive verksamhetskomponent. I exemplet ovan inneh�ller `MyTestBC` den enda verksamhetskomponenten. 

## Strukturen inom en verksamhetskomponent 
Direkt under `<SystemNamn>/trunk` ligger allts� alla verksamhetskomponenter f�r ett system. Varje verksamhetskomponent har i sin tur f�ljade struktur: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Kallkodstruktur_BCCMStructure.png)

I filsystemet ser det ut s�h�r: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Kallkodstruktur_BCFilstruktur.png )

Byggfilen `pom.xml` anv�nds f�r att bygga hela verksamhetskomponenten. Not: Katalogen `sql` syns inte i illustrationen ovan.
 
### applications 
 
Inneh�llet i `applications` beror p� vilken typ av enhet som ska drifts�ttas. En del verksamhetskomponenter bidrar inte med n�gon applikation utan bara med kompositer, i det fallet finns heller inga moduler. Det �r inte meningen att en applikation ska inneh�lla k�llkod (ska finnas i moduler och kompositer) f�rutom den extra kod som kan kr�vas f�r att producera till exempel en exekverbar JAR-fil (typiskt en klass med en main-metod).
Typiskt inneh�ll i en applikation �r artefakter f�r att bygga:
  * EAR-filer
  * Java Webstart arkiv
  * Exekverbara JAR-filer 

### modules 
Inneh�ller k�llkod f�r integrationstj�nster, som �terfinns under `intsvc`, web-applikationer som �terfinns i `web` och portlets, som finns under `portlets`. Strukturen inuti dessa f�ljer den standardiserade Maven-projektstrukturen (se [Maven](http://maven.apache.org )). 

Not: I fallet av en web-applikation ska modulen i stort sett inte inneh�lla n�gon k�llkod, ist�llet ska varje web-applikation plockas samman av �teranv�ndbara web-komponenter, se mer nedan.
 
#### intsvc 
Inneh�ller integrationstj�nster i form av Webservices, JMS eller Connector f�r ing�ende trafik.

I fallet av Webservice finns Apache CXF-konfigurationen h�r medan WSDL-fil, XML scheman och tillh�rande bindningsklasser finns under _schema_. 

#### web 
Inneh�ller en Webapplikation. Under `web` ligger endast den k�llkod som beh�vs f�r att packetera ihop ett antal kompositer till en webbapplikation, bland annat deployment deskriptorn `web.xml`. Alla vyfiler och �vriga resurser skall finnas som �teranv�ndbara kompositer under `composites`. 

Se dokument [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) f�r mer information.

#### portlet 
Denna katalog genereras ej av mavenpluginen i dagsl�get d� portlet-delen av RA �r under uppbyggnad. I dagsl�get f�r man skapa denna manuellt. 

Inneh�llet i denna katalog skall vara en Portlet. 

Portlets deployas vanligtvis sj�lvst�ndigt direkt i en portalserver, dvs den packas inte ihop i en applikation. Portleten kan sedan kommunicera med de komponenttj�nster som finns under svc - se [Anvisningar_Anslutningsskikt_Portlet.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc ) f�r mer information om detta och om en portlets uppbyggnad i allm�nhet.

### composites 

En komposit �r en �teranv�ndbar byggsten, till exempel en komponenttj�nst (som f�r anropas inom systemet, till skillnad fr�n integrationstj�nster, se avsnittet [intsvc](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur#intsvc ) ovan) eller ett antal sidor som tillsammans bildar en "dialog". Uppdelningen i kompositer h�rstammar bland annat fr�n kravet p� �teranv�ndbara anv�ndningsfall. En verksamhetskomponent kan vara av typen att den bara bidrar med kompositer, ingen applikation (och d� heller inga moduler). 

Respektive underkatalog inneh�ller den k�llkod som beh�vs f�r respektive komposit. Strukturen inuti komposit-delarna f�ljer den standardiserade Maven-projektstrukturen (se [Maven](http://maven.apache.org )).
#### svc 
Komponenttj�nster f�r verksamhetskomponenten. Dessa tj�nster exponeras bara inom systemet (och givetvis inom verksamhetskomponenten). F�r att exponera en tj�nst utanf�r systemgr�nsen beh�ver den exponeras som en integrationstj�nst, se avsnitt [intsvc](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur#intsvc ) ovan.
#### types 
Gemensamma typer som kan anv�ndas inom verksamhetskomponenten eller systemet. Exempel: 

  * klasser som exponeras som parametrar i komponenttj�nsternas interface, inklusive exception-klasser (b�de "checked" och "unchecked") och JPA-entiteter (f�rutsatt att de exponeras i komponenttj�nsternas interface).
  * hj�lpklasser som underl�ttar tolkandet av parameterklasserna, till exempel en klass med statiska konstanter som definerar de v�rden som ett f�lt i en parameter-klass (DTO) till�ts ha. 
#### webcomp 
H�r �terfinns �teranv�ndbara webkomponenter som bidrar till en webapplikation. Dessa packas i form av JAR-filer. 

Se sektion _web_ ovan samt dokument [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ).

#### schema 
Inneh�ller WSDL-filer och XML-scheman som anv�nds f�r integration via tj�nster som beskrivs i _intsvc_ ovan.

Scheman och WSDL-filer anv�nds h�r f�r att generera JAXB-bindningsklasser (bindning mellan Java och XML) som anv�nds inom verksamhetskomponenten och systemet (vi arbetar uteslutande enligt principen "contract-first", dvs bindningsklasserna genereras fr�n WSDL-filen). 

Notera att sj�lva kontraktet, i form av WSDL-fil och XML-scheman, i enlighet med _principen om kanoniska tj�nstegr�nssnitt_ och _principen f�r l�st kopplade tj�nster_ inte �gs av verksamhetskomponenten utan centralt (t ex finnas tillg�ngliga via en HTTP-server). Vid behov av WSDL-fil och schema i en verksamhetskomponent kopieras alla n�dv�ndiga scheman (�ven inkluderade/importerade scheman) in i schema-biblioteket under verksamhetskomponenten.

### sql 
F�rutom strukturen ovan skapas �ven en katalog `sql`, d�r eventuella sql-skript kan placeras. Denna syns inte i illustrationen ovan. 

## Paketering av en verksamhetskomponent  
Inf�r deploy packeteras en verksamhetskomponent vanligtvis enligt f�ljande:

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Kallkodstruktur_BCHierarkin.png)

En _applikation_ (vanligtvis i form av en ear-fil) inneh�ller ett antal _moduler_ (war-filer) som i sin tur inneh�ller _kompositer_ (jar-filer). 

Begreppet _applikation_ inom den tekniska arkitekturen inneb�r allts� en _paketering_ av den underliggande funktionaliteten i en verksamhetskompontent - att j�mf�ra med begreppet _system_ som, inom den logiska arkitekturen, betecknar ett antal, hierarkiskt ordnade verksamhetskomponenter. 

�ven moduler �r fr�mst att betrakta som _paketeringar_ av funktionalitet (�ven om de kan inneh�lla en del k�llkod - se ovan). 

Not: Portlets deployas vanligtvis sj�lvst�ndigt direkt i en portalserver, dvs den packas inte ihop i en applikation (ear-fil) utan deployas som en frist�ende modul/war-fil. 

## Namngivning 
### Namngivning av system 
Varje systems namn m�ste vara globalt unikt f�r att undvika namnkollisioner vid drifts�ttning.
### Namngivning av verksamhetskomponenter 
Namngivning av komponenter:
TODO: namnkonvention, t ex i form av prefix f�r verksamhetskomponenter ("e" f�r entitet osv) � st�m av mot �vriga referensarkitekturen. 




  
