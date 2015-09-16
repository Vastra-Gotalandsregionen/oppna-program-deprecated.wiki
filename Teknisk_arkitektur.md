



# Inneh�ll  


* Inneh�ll 
* Introduktion 
* Styrande principer 
 * Principen om kanoniska tj�nstegr�nssnitt 
 * Principen f�r organisationsoberoende 
 * Principen f�r l�st kopplade tj�nster 
 * Skiktprincipen 
 * Grundfunktionsprincipen 
 * Principen "En funktion en l�sning" 
 * Samverkansprincipen 
 * �garskapsprincipen 
* Detaljerade anvisningar 
* Exempelapplikationer och Proofs of Concept 
 * Exempelapplikationer 
  * Addressbook 
 * Proofs of Concept 
  * Schema-versioning 

# Introduktion 

Den tekniska arkitekturen inneh�ller principer och detaljerade riktlinjer f�r hur de logiska referensmodellerna konkret skall implementeras:

    * Styrande principer som best�mmer hur system skall designas f�r att uppfylla visionen.
    * Konkreta regelverk/anvisningar som hj�lper projekten att uppfylla principerna
    * Exempelapplikationer och Proof of Concepts (PoC)
    * Ramverkskod, verktyg f�r kodgenerering etc 

# Styrande principer  

F�ljande s� kallade _styrande principer_ skall vara g�llande i alla implementationer: 

  * Principen om kanoniska tj�nstegr�nssnitt
  * Principen f�r organisationsoberoende
  * Principen f�r l�st kopplade tj�nster
  * Skiktprincipen
  * Grundfunktionsprincipen
  * Principen "En funktion en l�sning"
  * Samverkansprincipen
  * �garskapsprincipen

## Principen om kanoniska tj�nstegr�nssnitt  

Integrationstj�nster skall organiseras i _verksamhetsdom�ner_ och publiceras i namnrymder motsvarande dessa dom�ner.  

En _tj�nstedom�n_ �r en upps�ttning gr�nssnittsdefinitioner f�r en verksamhetsdom�n, t.ex. "Best�llning och Svar". 

All integration mellan processer och system sker via dessa s.k. kanoniska gr�nssnitt.

## Principen f�r organisationsoberoende  

System ska i alla avseenden kunna anv�ndas p� nationell niv�, t.ex. ska tj�nstegr�nssnitt och informationsmodeller ha en nationell vy av informationen.

## Principen f�r l�st kopplade tj�nster  

All integration sker mot integrationstj�nster publicerade av _Plattform f�r Tj�nsteorienterad Integration_ (PTI) - inte direkt mot publicerande system. PTI ska fungera som en region�vergripande tj�nste-m�klare som synligg�r alla regionens tj�nster via kanoniska gr�nssnitt och ansvarar f�r samverkan med nationella tj�nster.

## Skiktprincipen  

Systems presentationsskikt ska kunna kompletteras eller ers�ttas utan ingrepp i applikationslogiken. 

## Grundfunktionsprincipen  

System ska baseras p� gemensamma grundfunktioner - inte inkludera interna motsvarigheter.

## Principen "En funktion en l�sning" 

Vi efterstr�var en l�sning f�r varje funktion. Systemst�d ska upphandlas, utvecklas och drifts�ttas med detta i �tanke. Denna princip relaterar till Grundfunktionsprincipen.

## Samverkansprincipen 

System ska vara anslutna till regionala och nationella standards f�r samverkan, d�r s� �r till�mpbart. Vid upphandling tas h�nsyn till standards under utveckling.

Standards som i en framtid f�rv�ntas bli till�mpbara: 
  * Teknisk samverkan: BIF, Teknisk RIV, Siths etc
  * Semantisk samverkan: HL7, � 

## �garskapsprincipen 

Referensarkitekturens instansiering ska ske i harmoni med organisationens ansvarsstrukturer. Detta kan leda till kompromisser mellan ideal arkitektur och krav p� livscykelhantering.

Tj�nstedom�ner och system ska ha definierade �gare f�r livscykelns alla faser. Respektive systemf�rvaltare �ger sina anpassningskomponenter, �ven om de tekniskt realiseras i PTI.

# Detaljerade anvisningar  

Den tekniska arkitekturen definierar detaljerade anvisningar inom en rad omr�den: 

*Ramverk/komponenter:*
  *  [ Strukturerad_Forteckning ]  ( Strukturerad_Forteckning )  - Beskriver de externa komponenter/ramverk som ska anv�ndas inom respektive omr�de. 

*Utvecklingsmilj� och "komma ig�ng" (Java EE):*
  *  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  - Beskriver hur man praktiskt s�tter upp sin utvecklingsmilj� f�r att komma ig�ng med utveckling av RA-system och komponenter. 

*K�llkodsstruktur:*
  *  [ Anvisningar_Kallkodstruktur ]  ( Anvisningar_Kallkodstruktur )  - Beskriver k�llkodsstrukturen och dess koppling till referensarkitekturen. 
  *  [ Anvisningar_Beroenden_Mellan_Komponenter ]  ( Anvisningar_Beroenden_Mellan_Komponenter )  - Beskriver hur beroenden inom och mellan verksamhetskomponenter fungerar. 

*Anvisningar f�r utveckling av system och verksamhetskomponenter (Java EE):*
  * [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) - Beskriver hur man utvecklar anslutningsskiktet som en webbapplikation, inkl den valda teknikstacken f�r Java EE-webblagret. 
  *  [ Anvisningar_Anslutningsskikt_formularhantering_XForms ]  ( Anvisningar_Anslutningsskikt_formularhantering_XForms )  - Beskriver hur man utvecklar formul�r mha standarden XForms. 
  * [Anvisningar_Anslutningsskikt_Portlet.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc ) - Beskriver hur man utvecklar sitt anslutningsskikt mha portlets. 
 *  [ Anvisningar_Anslutningsskikt_WebServices ]  ( Anvisningar_Anslutningsskikt_WebServices )  - Beskriver hur man utvecklar sitt anslutningsskikt mha webservices i Java,  g�ller b�de f�r integrationstj�nster och komponenttj�nster (i de fall komponenttj�nsterna �r implementerade som web services). 
 *  [ Anvisningar_Verksamhetsskikt ]  ( Anvisningar_Verksamhetsskikt )  - Beskriver hur man utvecklar sitt verksamhetsskikt i Java.
 *  [ Anvisningar_Resursskikt ]  ( Anvisningar_Resursskikt )  Beskriver hur man utvecklar sitt resursskikt i Java.

*Konfigurationshantering:* 
  * [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc ) - Anvisningar om hur man versionerar maven-artefakter, lablar i subversion etc. 
  * [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ) - Anvisningar om verktyget subversion.

*Kontinuerlig integration:*
  * [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc ) - Beskriver hur man s�tter upp kontinuerlig integration f�r projekt med hj�lp av verktyget Continuum. OBS: Informationen �r inaktuell och beh�ver uppdateras efter open sourcening. 

*Web Services:*
  *  [ Anvisningar_WSDL_design ]  ( Anvisningar_WSDL_design )  - Detaljerade anvisningar f�r wsdl-design. Versionshanteringsstrategin f�rtydligas ytterligare genom ett PoC. 
  *  [ Anvisningar_Versionering_XMLSchema ]  ( Anvisningar_Versionering_XMLSchema )  - Detaljerade anvisningar f�r versionering av XML-scheman. Versionshanteringsstrategin f�rtydligas ytterligare genom ett PoC. 
  *  [ Anvisningar_Anslutningsskikt_WebServices ]  ( Anvisningar_Anslutningsskikt_WebServices )  - Beskriver hur man skall implementerar webservices i Java, g�ller b�de f�r integrationstj�nster och komponenttj�nster (i de fall komponenttj�nsterna �r implementerade som web services). 



# Exempelapplikationer och Proofs of Concept 
## Exempelapplikationer  

Exempelapplikationernas syfte �r att visa olika aspekter av referensarkitekturen. I dagsl�get finns en exempelapplikation, _addressbook_.  

### Addressbook  

"Addressbook" �r ett system med f�ljande verksamhetskomponenter: 

  * "address" �r en entitetskomponent som inneh�ller funktionalitet f�r att hantera adress-information. Verksamhetskomponenten inneh�ller b�de en webbapp (som visar hur ramverken Facelets och Spring Webflow ska anv�ndas) och en integrationstj�nst, som visar hur man implementerar system-till-system-integration. 
  * "address-wsclient" �r ett exempel p� en processkomponent som implemnenterar en webservice-klient. Det �r ett litet exempel med fokus p� att visa hur man implementerar klient-delen av en webservice. 

## Proofs of Concept  

Proof of Concept (PoC)-projekten ska inte bestraktas som exempel/instansieringar av referensarkitekturen. De utg�r ist�llet "bevis" p� olika tekniska aspekter av referensarkitekturen - och kan anv�ndas som exempel p� dessa specifika aspekter. 

I dagsl�get finns det ett PoC som bevisar versioneringsstrategin av webservices (WSDL-filer och XML-scheman).

### Schema-versioning  
Detta PoC syftar till att bevisa versioneringsstrategin f�r web services och xml scheman  som �terfinns i   [ Anvisningar_WSDL_design ]  ( Anvisningar_WSDL_design )  och  [ Anvisningar_Versionering_XMLSchema ]  ( Anvisningar_Versionering_XMLSchema )  och utg�r exempel p� hur man konkret g�r till v�ga n�r man versionerar sina webservices.  Exemplet �r f�r�ndrat/f�renklat i n�gra avseenden gentemot en "riktig" implementation:

  * Webservicarna (dvs endpoint-projekten) �r gjorda f�r att kunna k�ras standalone (men de g�r �ven att deploya till Tomcat). I ett normalt scenario skulle webservice implementationen deployas till en applikationsserver.
  * Klienterna �r vanliga java-appliationer.
  * F�r att exemplet skall bli tydligt �r WSDL- och Schema-filer �r namngivna med fullst�ndig version. I ett verkligt scenario skall filerna namnges enligt de regler som finns beskrivna i dokumenten ovan.

PoC't best�r av en web service i 3 olika (minor) versioner, 1.0, 1.1 samt 1.2 med tillh�rande server-implementationer och klienter. WSDL och Schema-filer �r definierade i projekten:

  * schema-v1.0
  * schema-v1.1
  * schema-v1.2

I ovanst�ende projekt �terfinns �ven genererad server- och klientkod f�r respektive version av tj�nsten.

I schema-filerna har xsd:any anv�nts f�r att uppn� fram�t- och bak�tkompatibilitet, se mer i  [ Anvisningar_Versionering_XMLSchema ]  ( Anvisningar_Versionering_XMLSchema ) .

I endpoint-modulerna finns en dummy-implementation av respektive version av tj�nsten:

  * endpoint-v1.0
  * endpoint-v1.1
  * endpoint-v1.2

Motsvarande klienter �terfinns i:

  * client-v1.0
  * client-v1.1
  * client-v1.2

B�de endpoints och klienter har beroenden (maven-dependencies) till schema-projekten (respektive version �r mappad mot samma schema-version, dvs endpoint-v1.2 och client-v1.2 �r beroende av schema-v1.2 osv).

Ut�ver dessa projekt finns ett projekt, common, som inneh�ller viss gemensam kod f�r att att k�ra web services och klienter. Notera att denna kod inte �r t�nkt f�r skarpa webservices, utan bara visar p� versioneringsstrategin.

Alla versioner av klienten skall g� att k�ra mot alla versioner av endpointen, dvs exemplet visar att strategin uppfyller b�de fram�t- och bak�tkompatibilitet.  




 
