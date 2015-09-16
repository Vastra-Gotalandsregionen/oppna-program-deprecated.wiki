



#Bibliotek och ramverk f�r !JavaScript

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r anv�ndning av bibliotek eller ramverk f�r !JavaScript. Dokumentets m�lgrupp �r i f�rsta hand utvecklare som har behov av att anv�nda !JavaScript f�r att f�rfina en webbl�snings gr�nssnitt. Goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
F�r att underl�tta och snabba upp mer avancerad !JavaScriptprogrammering har de senaste �ren ett stort antal bibliotek och ramverk f�r !JavaScript kommit ut. De allra flesta �r open source och kostnadsfria f�r vem som helst att anv�nda.

!JavaScriptbibliotek har b�de f�r- och nackdelar som det �r viktigt att vara medveten om.

F�rdelar:

  * Snabbar upp rutinm�ssiga delar av utvecklingen
  * Hj�lper till att hantera skillnader i hur olika webbl�sare hanterar delar av !JavaScriptspr�ket
  * Tillhandah�ller funktionalitet som kan ta l�ng tid att utveckla sj�lv

Nackdelar:

  * Abstraherar delar av koden, vilket kan g�ra det sv�rare att fels�ka
  * Lockar l�tt till �veranv�ndning, vilket kan leda till sv�ranv�nda, otillg�ngliga och l�ngsamma webbl�sningar
  * Kan leda till att !JavaScriptkod skrivs med en syntax som inte liknar normal !JavaScript, vilket g�r det sv�rare f�r utvecklare som inte �r bekanta med ett visst bibliotek att s�tta sig in i n�gon annans kod

Trots de nackdelar som finns v�ger f�rdelarna �ver, s� !JavaScriptbibliotek b�r anv�ndas d�r det �r befogat, det vill s�ga d�r det snabbar upp och f�renklar utvecklingen av webbl�sningar som kan g�ras mer anv�ndbara med hj�lp av !JavaScript.

##jQuery
Efter att ha utv�rderat ett antal av de !JavaScriptbibliotek som finns att v�lja p� �r rekommendationen att i f�rsta hand anv�nda [jQuery](http://jquery.com/ ). Anledningarna �r flera:

  * Det �r ett omfattande bibliotek som t�cker de flesta behov som kan t�nkas uppst�
  * Det har ett brett st�d bland utvecklare
  * jQuery har ett bra webbl�sarst�d som finns beskrivet i [Browser Compatibility](http://docs.jquery.com/Browser_Compatibility )

P� jQuerys webbplats finns biblioteket att ladda ner i en rad olika konfigurationer. D�r finns �ven API-dokumentation, demos, blogginl�gg och l�nkar till exempel p� hur andra utvecklare har anv�nt jQuery.

###Plugins
En sak som lockar m�nga till jQuery �r den uppsj� av plugins som finns f�r ut�kad funktionalitet. Det �r naturligtvis bra att det finns f�rdig kod som man kan anv�nda, men tyv�rr h�ller m�nga plugins en l�g kvalitetsniv�, framf�rallt n�r det g�ller tillg�nglighet. D�rf�r m�ste man innan man anv�nder en plugin noga unders�ka att den uppfyller f�ljande grundl�ggande krav:

  * Funktionaliteten ska vara anv�ndbar och begriplig �ven f�r personer som inte anv�nder mus
  * Det ska finnas alternativ f�r webbl�sare som har JavaScript inaktiverat
  * Pluginen ska vara _unobtrusive_, allts� inte kr�va till�gg i HTML-koden som orsakar problem eller f�rvirring n�r JavaScript saknas
  * Funktionaliteten ska vara sk�rml�sarv�nlig

Om speciella fall uppst�r som kr�ver funktionalitet som inte finns i jQuery kan det vara relevant att v�lja ett annat bibliotek. I s�dana fall b�r dock det valet motiveras sakligt och inte vara baserat p� personligt godtycke.

##YUI Library
Tidigare rekommenderades [Yahoo! YUI](http://developer.yahoo.com/yui/ ) som f�rstahandsval av Javascriptbibliotek f�r alla typer av webbl�sningar. Nu �r det i f�rsta hand aktuellt f�r funktioner (portlets eller applikationer) som ska k�ras p� Liferay eftersom det anv�nder Alloy, ett ramverk byggt p� YUI 3. F�r s�dana l�sningar ska Alloy anv�ndas.

F�r andra typer av l�sningar kan YUI anv�ndas om behovet finns, men jQuery �r f�rstahandsval.

##Progressive enhancement
Precis som i all gr�nssnittsutveckling g�ller det att !JavaScriptbibliotek ska anv�ndas enligt principen f�r progressive enhancement, det vill s�ga att man f�rst bygger en stabil grund som fungerar utan !JavaScript, f�r att sedan anv�nda !JavaScript f�r att f�rfina gr�nssnittet och g�ra det enklare och snabbare att anv�nda.

##Referenser
  1.  jQuery-dokumentation http://docs.jquery.com/Main_Page
  1.  YUI: http://developer.yahoo.com/yui/
  1.  Alloy: http://alloy.liferay.com/
