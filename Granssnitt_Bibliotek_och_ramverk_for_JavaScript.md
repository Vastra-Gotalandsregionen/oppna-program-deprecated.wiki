#labels Project-RA,Gränssnitt

#Bibliotek och ramverk för !JavaScript

##Sammanfattning
_Detta dokument innehåller riktlinjer för användning av bibliotek eller ramverk för !JavaScript. Dokumentets målgrupp är i första hand utvecklare som har behov av att använda !JavaScript för att förfina en webblösnings gränssnitt. Goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
För att underlätta och snabba upp mer avancerad !JavaScriptprogrammering har de senaste åren ett stort antal bibliotek och ramverk för !JavaScript kommit ut. De allra flesta är open source och kostnadsfria för vem som helst att använda.

!JavaScriptbibliotek har både för- och nackdelar som det är viktigt att vara medveten om.

Fördelar:

  * Snabbar upp rutinmässiga delar av utvecklingen
  * Hjälper till att hantera skillnader i hur olika webbläsare hanterar delar av !JavaScriptspråket
  * Tillhandahåller funktionalitet som kan ta lång tid att utveckla själv

Nackdelar:

  * Abstraherar delar av koden, vilket kan göra det svårare att felsöka
  * Lockar lätt till överanvändning, vilket kan leda till svåranvända, otillgängliga och långsamma webblösningar
  * Kan leda till att !JavaScriptkod skrivs med en syntax som inte liknar normal !JavaScript, vilket gör det svårare för utvecklare som inte är bekanta med ett visst bibliotek att sätta sig in i någon annans kod

Trots de nackdelar som finns väger fördelarna över, så !JavaScriptbibliotek bör användas där det är befogat, det vill säga där det snabbar upp och förenklar utvecklingen av webblösningar som kan göras mer användbara med hjälp av !JavaScript.

##jQuery
Efter att ha utvärderat ett antal av de !JavaScriptbibliotek som finns att välja på är rekommendationen att i första hand använda [jQuery](http://jquery.com/). Anledningarna är flera:

  * Det är ett omfattande bibliotek som täcker de flesta behov som kan tänkas uppstå
  * Det har ett brett stöd bland utvecklare
  * jQuery har ett bra webbläsarstöd som finns beskrivet i [Browser Compatibility](http://docs.jquery.com/Browser_Compatibility)

På jQuerys webbplats finns biblioteket att ladda ner i en rad olika konfigurationer. Där finns även API-dokumentation, demos, blogginlägg och länkar till exempel på hur andra utvecklare har använt jQuery.

###Plugins
En sak som lockar många till jQuery är den uppsjö av plugins som finns för utökad funktionalitet. Det är naturligtvis bra att det finns färdig kod som man kan använda, men tyvärr håller många plugins en låg kvalitetsnivå, framförallt när det gäller tillgänglighet. Därför måste man innan man använder en plugin noga undersöka att den uppfyller följande grundläggande krav:

  * Funktionaliteten ska vara användbar och begriplig även för personer som inte använder mus
  * Det ska finnas alternativ för webbläsare som har JavaScript inaktiverat
  * Pluginen ska vara _unobtrusive_, alltså inte kräva tillägg i HTML-koden som orsakar problem eller förvirring när JavaScript saknas
  * Funktionaliteten ska vara skärmläsarvänlig

Om speciella fall uppstår som kräver funktionalitet som inte finns i jQuery kan det vara relevant att välja ett annat bibliotek. I sådana fall bör dock det valet motiveras sakligt och inte vara baserat på personligt godtycke.

##YUI Library
Tidigare rekommenderades [Yahoo! YUI](http://developer.yahoo.com/yui/) som förstahandsval av Javascriptbibliotek för alla typer av webblösningar. Nu är det i första hand aktuellt för funktioner (portlets eller applikationer) som ska köras på Liferay eftersom det använder Alloy, ett ramverk byggt på YUI 3. För sådana lösningar ska Alloy användas.

För andra typer av lösningar kan YUI användas om behovet finns, men jQuery är förstahandsval.

##Progressive enhancement
Precis som i all gränssnittsutveckling gäller det att !JavaScriptbibliotek ska användas enligt principen för progressive enhancement, det vill säga att man först bygger en stabil grund som fungerar utan !JavaScript, för att sedan använda !JavaScript för att förfina gränssnittet och göra det enklare och snabbare att använda.

##Referenser
  1. jQuery-dokumentation http://docs.jquery.com/Main_Page
  1. YUI: http://developer.yahoo.com/yui/
  1. Alloy: http://alloy.liferay.com/
