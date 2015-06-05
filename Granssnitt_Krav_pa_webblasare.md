#labels Project-RA,Gränssnitt

#Krav på webbläsare

##Sammanfattning
_Detta dokument innehåller riktlinjer för vilka krav som ställs på webbläsare för att de ska erhålla full funktionalitet och presentationskvalitet när de används med webblösningar inom Öppna program. Dokumentet innehåller även exempel på aktuella webbläsare som lever upp till dessa krav och som man därför ska basera funktionstest i webbläsare på._

_Dokumentets målgrupp består i första hand av beställare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministratörer som vill kontrollera att det de levererar håller önskad kvalitet. Relativt goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Utvecklingen av webbläsare går allt mer mot bättre stöd för de öppna standarder som ingår i [Open Web Platform](http://en.wikipedia.org/wiki/Open_Web_Platform), även kallade webbstandarder. Därför ska även all gränssnittsrelaterad kod använda sig av webbstandarder och undvika proprietära eller icke standardiserade element, attribut eller egenskaper.

Genom att separera all gränssnittskod i tre lager – struktur och innehåll, presentation samt beteende – blir det möjligt att bibehålla en användbar och tillgänglig grundfunktionalitet även utan presentations- och/eller beteendelagren.

För att uppnå full funktionalitet behöver en webbläsare ha fullgott stöd för följande:

  * *Struktur och innehåll:* [HTML 4.01](http://www.w3.org/TR/html4/) eller senare
  * *Presentation:* [CSS 2.1](http://www.w3.org/TR/CSS21/) eller senare
  * *Beteende:* [DOM Level 2](http://www.w3.org/DOM/DOMTR#dom2) eller senare

Dock ska stöd för HTML 4.01 (vilket i praktiken även innebär även [XHTML 1.0](http://www.w3.org/TR/xhtml1/)) vara tillräckligt för att kunna ta del av informationen och använda webblösningar på en _grundläggande_ nivå. Det finns alltså i det fallet inga krav på bibehållen presentation (CSS) eller kompletterande gränssnittsfunktionalitet (!JavaScript) – det behöver inte se likadant ut eller fungera på precis samma sätt.

Ingen befintlig webbläsare har hundraprocentigt och helt felfritt stöd för någon av de angivna rekommendationerna. Därför måste vissa avvikelser accepteras och hanteras. Exempel på sådana avvikelser är det ofullständiga stödet för CSS 2.1 i Internet Explorer 7 och äldre samt avsaknad av stöd för HTML5 och CSS 3 i Internet Explorer 8 och äldre.

*Det är viktigt att förstå och acceptera att webblösningar inte nödvändigtvis ser exakt likadana ut i olika webbläsare. Vissa skillnader i presentation är ofrånkomliga och helt i linje med webbens heterogenitet.*

##Aktuella webbläsare
Att namnge specifika webbläsare och versioner av dem är vanskligt eftersom utvecklingen går snabbt. De allmänna kraven på vad webbläsare ska stödja samt en professionell bedömning kommer att behöva användas från fall till fall.

Det som kan sägas är vilka webbläsare som i nuläget (vid detta dokuments senaste uppdatering) anses ha tillräckligt bra stöd för webbstandarder för att uppnå full funktionalitet och fullgod presentation.

Man kan dela in webbläsare i olika familjer beroende på vilken renderingsmotor de använder. Följande familjer, med exempel på webbläsare, är tillräckligt spridda och moderna för att de ska vara relevanta att testa i:

  * [Gecko](http://en.wikipedia.org/wiki/Gecko_%28layout_engine%29) (Firefox)
  * [WebKit](http://en.wikipedia.org/wiki/WebKit) (Chrome, Safari)
  * [Presto](http://en.wikipedia.org/wiki/Presto_%28layout_engine%29) (Opera)
  * [Trident](http://en.wikipedia.org/wiki/Trident_%28layout_engine%29) (Internet Explorer för Windows)

I dagsläget gäller följande "basversioner" av olika webbläsare som ingår i dessa familjer:

  * Firefox 4
  * Chrome 14
  * Safari 5
  * Opera 11
  * Internet Explorer 7 (se dock separat avsnitt om Internet Explorer-versioner)

I dessa versioner och senare bör såväl presentation som funktionalitet vara fullgod, med undantag för Internet Explorer (se nedan). Nyare versioner, eller helt nya webbläsare som inte nämns här, bör inte framkalla problem såvida inte deras stöd för webbstandarder försämras, vilket får anses som mindre troligt.

## Internet Explorer-versioner 
Det är inte förrän i version 9 som IE har fått acceptabelt stöd för [HTML5](http://www.w3.org/TR/html5/) och [http://www.w3.org/Style/CSS/current-work CSS 3]. Uppgraderingstakten för IE är dessutom betydligt långsammare än för övriga webbläsare, vilket gör att äldre versioner fortfarande används av relativt många, beroende på vilken målgrupp man har. Det innebär att äldre versioner av IE blir specialfall som man kan hantera på olika sätt.

  1. Godta skönhetsfel och avsaknad av visuella "finesser" som rundade hörn, fallskuggor, toningar med mera
  1. Använd lösningar som [CSS3 PIE](http://css3pie.com/) för att emulera vissa delar av CSS 3
  1. Implementera rundade hörn och andra visuella effekter som bygger på CSS 3 på gammaldags sätt med extra HTML-element och bilder

Vilken strategi man väljer beror på målgrupp och hur viktigt det är att den visuella formen bibehålls. En generell rekommendation är ändå att så långt det är möjligt acceptera att webblösningar inte kommer att se lika bra ut i äldre webbläsare. Det sparar tid vid utvecklingen och snabbar upp webblösningen för besökaren eftersom man inte behöver implementera hack och skriptberoende lösningar som tar tid att ladda ned och rendera.

## Äldre webbläsare 
För äldre webbläsare gäller generellt att de antingen visar gränssnittet med vissa skönhetsfel eller att de visar gränssnittet helt utan extern form, det vill säga enbart baserat på sina egna fördefinierade stilmallar. Äldre versioner av Firefox, Chrome, Safari och Opera än de som anges som basversioner ger i många fall acceptabel funktionalitet och presentation.

Nedlagda webbläsare som Netscape 4 och Internet Explorer för Mac OS når inte upp till den nivå som krävs för full funktionalitet och fullgod presentation. Därför blir deras funktionalitet begränsad till den som uppnås med enbart HTML-lagret.

Internet Explorer 6 har inte heller det stöd för webbstandarder som krävs av en modern webbläsare, men den används av tillräckligt många får att det är värt att kontrollera att gränssnittet åtminstone fungerar hjälpligt i den. Skönhetsfel är godtagbara.

Mer information om denna typ av strategi för webbläsarstöd finns i [Graded Browser Support](http://yuilibrary.com/yui/docs/tutorials/gbs/) på Yahoo! Developer Network.

Inga versioner av någon webbläsare ska medvetet utestängas.

##Tolkning av resultaten
Eventuella problem som uppstår vid testning i webbläsare kan delas in i två grupper – skönhetsfel och funktionsfel – där funktionsfel är betydligt allvarligare än skönhetsfel.

###Funktionsfel
Med funktionsfel avses problem som leder till att den som använder den aktuella webbläsaren inte på ett tillfredsställande sätt kan ta del av den information eller utföra de uppgifter som webblösningen tillhandahåller.

###Skönhetsfel
Med skönhetsfel avses problem som leder till att webblösningens visuella presentation i den aktuella webbläsaren inte är optimal. Observera att smärre skillnader i presentation, särskilt när det gäller textuppritning, är oundvikliga när man jämför olika webbläsare på olika plattformar.

##Åtgärdande av fel

###Funktionsfel
Funktionsfel skall åtgärdas.

###Skönhetsfel
Skönhetsfel som innebär försämrad läsbarhet eller tillgänglighet *skall* åtgärdas. Övriga skönhetsfel _bör_ åtgärdas.

##Referenser
  1. HTML 4.01: http://www.w3.org/TR/html4/
  1. HTML5: http://www.w3.org/TR/html5/
  1. XHTML 1.0: http://www.w3.org/TR/xhtml1/
  1. CSS 2.1: http://www.w3.org/TR/CSS21/
  1. CSS 3: http://www.w3.org/Style/CSS/current-work
  1. DOM Level 2: http://www.w3.org/DOM/DOMTR1.dom2
  1. Gecko: http://en.wikipedia.org/wiki/Gecko_%28layout_engine%29
  1. !WebKit: http://en.wikipedia.org/wiki/WebKit
  1. Presto: http://en.wikipedia.org/wiki/Presto_%28layout_engine%29
  1. Trident: http://en.wikipedia.org/wiki/Trident_%28layout_engine%29
