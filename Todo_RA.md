



# Utest�ende punkter 

Not: Punkterna i denna lista b�r flyttas �ver till _issues_.
 
|| *Datum* || *Omr�de* || *�mne/krav* ||
|| ||�*Anvisningar* || || 
||9/24/08||!Anvisningar_Anslutningsskikt_Webb.doc||Dokumentet beh�ver fyllas p� rej�lt.||
||9/26/08 ||!Anvisningar_Kontinuerlig_Integration.doc||Vi har bytt KI-servern Continuum mot Hudson -> uppdatera dokumentet. Efter open sourceningen kommer detta dessutom igen att bytas ut mot en SaaS-l�sning fr�n atlassian.||
||10/28/08||Alla anvisningar/dokument||Inf�r open sourcening: Ta alla dokument till en generell version/niv�. ||
||10/28/08|| [ Logisk_arkitektur ]  ( Logisk_arkitektur ) ||Ut�ka/f�renkla dokumentationen av den logiska metamodellen med exempel och definition av termer.||
||10/28/08||Generella krav-dokument (att anv�ndas vid upphandlingar).||Se �ver dessa dokument. ||
||02/20/09||!Anvisningar_Anslutningsskikt_Webb.doc|| F�rb�ttra felhanteringen i applikationen n�r t.ex. en session f�r time-out. ||
||02/20/09||Teknisk arkitektur|| Se �ver principerna. Ta fram principer f�r den inre arkitekturen. ||
||02/20/09||Grundl�ggande krav p� refarken|| Se �ver kravbilden, ffa kravet p� �taranv�ndbara anv�ndningsfall. Nya krav fr�n projekten: B�ttre st�dja sm�, snabba projekt, b�ttre st�d f�r s�kverktyg a la google som "spindlar" applikationerna. Utifr�n detta b�r sedan den tekniska arkitekturen g�s igenom (inkl teknikstacken). ||
||02/25/09||Teknisk arkitektur|| Se �ver vilka ramverk och tekniker som ska vara till�tna f�r (distribuerad) kommunikation inom ett system eller en verksamhetskomponent (dvs n�r komponenttj�nster anropas). Dels beh�ver vi ha regler f�r att minska floran av tekniker och dels beh�ver de tekniker som anv�nds verifieras mot bl a s�kerhetsm�ssiga krav (med BIF och v�rdtj�nster kommer krav p� SAML etc).||
||02/25/09||Teknisk arkitektur|| I dagsl�get �r det inte utrett var k�llkoden f�r sk komponenttj�nster som beh�ver exponeras �ver en distribuerad mil� skall ligga. Sj�lva implementationen ligger ju i svc men, t ex i webservicefallet beh�vs �ven ett web-projekt. Nuvarande f�rslag �r att skapa ett nytt projekt under modules d�r implementationen f�r ligga (i webservicefallet (ev) wsdl-fil, XML schema och Apache CXF-konfig av tj�nsten som sedan �terfinns under svc). Not: Dessa webservices beh�ver inte f�lja samma strikta regler som integrationstj�nsterna, detta b�r dock ocks� utredas n�rmare d� vissa av reglerna kan vara applicerbara �ven h�r. Se �ven punkten ovan. ||
||02/25/09||!Anvisningar_Anslutningsskikt_Portlet.doc||Dokumentet beh�ver fyllas p� rej�lt, se punkterna nedan om portlets under Teknik/Implementation.||
||3/06/09||!Anvisningar_Anslutningsskikt_Portlet.doc||�ndra bilden som visar att en portlet accessar en integrationstj�nst - det b�r vara en komponenttj�nst ist�llet.||
||3/06/09	|| [ Anvisningar_Resursskikt ]  ( Anvisningar_Resursskikt ) || Skriva anvisningar f�r resursskiktet, inkl JPA. H�nger ihop med punkten om att inf�ra JPA-exemplet nedan.||
||3/06/09	|| [ Anvisningar_Verksamhetsskikt ]  ( Anvisningar_Verksamhetsskikt ) || Skriva anvisningar f�r verksamhetsskiktet.||
||3/06/09	|| [ Logisk_arkitektur ]  ( Logisk_arkitektur ) || H�nvisa till nationella arkitekturen f�r den yttre arkitekturen - ist�llet f�r att ha en "egen". Den nationella �r en vidareutveckling av 3rs referensarkitektur (Se T-boken p� http://www.carelink.se/utvecklingsarbete/sakerhet/nationell_arkitektur/vit-bokens_tekniska_arkit/).||
||3/9/09	||Teknisk arkitektur|| Dokumentera vilka delar av RA som �r utbytbara.	Det �r sv�rt f�r en potentiell anv�ndare att se vilka delar av RA som �r utbytbara och vilka som inte �r det. G�r det t ex att byta versionshanteringssystem eller n�got webbramverk och fortfarande dra nytta av RA? Dokumentera p� vilka s�tt den tekniska implementationen av RA �r "konfigurerbar".||
||3/9/09	||Teknisk arkitektur|| Dokumentera testade milj�er (not: info finns i den introducerande powerpointen men skulle kunna f�rtydligas p� en egen wiki-sida t ex).||
||3/9/09	|| - || Ta fram en introduktion p� engelska.||
||3/9/09	|| - || �verf�r alla word-dokument till wiki-form.||
||3/9/09	|| Teknisk arkitektur || Ta fram/peka ut coding conventions som en del av RA-dokumentationen.||
||3/9/09	|| Notices || Inf�r open sourcening: Skapa en notices-fil.||
||3/9/09	|| Kommande || Ut�ka RA med en explicit ansats f�r enhetstest. Ansatsen  b�r t ex inneh�lla vilka ramverk som skall anv�ndas f�r test, mockning etc.||
||3/9/09	|| Kommande || Ut�ka RA med en explicit ansats f�r integrationstest. Ansatsen b�r t ex inneh�lla vilka ramverk som skall anv�ndas f�r integrationstest, t ex dbUnit etc.||
||3/9/09	|| - || Skriv om xml versioneringsdokumentet s� det blir frist�ende fr�n Vervas riktlinjer (finns inte l�ngre tillg�ngligt).||
|| || *Teknik/Implementation* || ||
||9/12/08	||Web-UI||Spring Webflow: uppgradera till version 2.x (st�rre �ndring, ej bak�tkompatibel)||
||9/24/08	||Databasaccess|| Inf�ra JPA-exemplet (kr�ver viss omstrukturering av exempelapplikationen)||
||20/02/09	||Portlet||Reda ut vilka ramverk/teknikstack som skall anv�ndas vid portletutveckling. Refarkens ramverk fungerar ej rakt av i Websphere Portal 6.1. Uppdatera anvisningarna h�refter.||
||20/02/09      ||Portlet||Reda ut hur web services skall anropas ifr�n en portlet (Apache CXF fungerar ej rakt av i Websphere Portal 6.1.). Uppdatera anvisningarna h�refter.||
||03/03/09	||Felhantering|| Dokumentera hur felhantering i allm�nhet ska implementeras och specifikt hur man ska hantera n�r ett fl�de timear ut.||
||3/9/09	|| Test || Ut�ka referens-systemen med exempel p� enhetstester enligt den kommande enhetstestansatsen (se punkt ovan).||
||3/9/09	|| Test || Ut�ka referens-systemen med exempel p� integrationstester enligt den kommande integrationstestansatsen (se punkt ovan).||
||3/9/09	|| Test  || Skriv enhetstester f�r ramverkskoden.||
||3/9/09	|| Koddokumentation  || Ut�ka koddokumenatationen f�r ref-systemet och poc-projekten med mer utf�rlig javadoc etc.||
||	27/3/09|| WSDL/Xml-schema guidelines och refappen addressbook || Namngivingen av XML Scheman st�mmer ej med anvisningarna (xml scheman �r namngivna med major_minor men ska bara ha major enligt anvisningen). URLen till web servicen st�mmer ej heller i refappen kontra anvisningen (ska inneh�lla major-versionsnummer). Vi beh�ver �ven g� igenom anvisningarna map namngivningskonventioner f�r namespaces, de inneh�ller nu ett element "core" som �r lite oklart? ||
|| || *Verktyg* || ||	
||9/15/08||Maven2 + Eclipse||Introduce the m2eclipse-plugin instead of the current way of integrating Maven2 with Eclipse. Requires change in scaffolding-plugin (javg-template) where project-files should be generated and checked into Subversion (remove ignores). Uppdatera anvisning f�r Maven2.||
