#labels Project-RA,Gränssnitt

#Introduktion till Gränssnittsriktlinjer

##Sammanfattning
_Detta dokument ger en Introduktion till de dokument som beskriver de krav som ställs på gränssnittskod (HTML/XHTML, CSS, !JavaScript, RSS/XML) för webblösningar._

_Dokumentets målgrupp är i första hand beställare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministratörer som vill kontrollera att det de levererar håller önskad kvalitet. Relativt goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed. Därför finns ett antal dokument som beskriver vilka specifikationer som är aktuella, ger råd om hur man skriver gränssnittskod som fungerar på så många plattformar och för så många användare som möjligt, samt visar hur man kan kvalitetstesta sin kod.

##Riktlinjernas syfte
Riktlinjerna har följande huvudsyften:

  * Att säkerställa kvaliteten på den kod som når slutanvändarens webbläsare med avseende på allmän kodkvalitet, plattformsoberoende och teknisk tillgänglighet.
  * Att underlätta underhåll och snabba upp utveckling i projekt där olika utvecklare deltar krävs att man har en gemensam grund för den kod man skriver.

##Översikt av riktlinjedokument

Det som tas upp av gränssnittsriktlinjer inom Öppna program berör öppna standarder, det som ofta kallas för [Open Web Platform](http://en.wikipedia.org/wiki/Open_Web_Platform). För att nå så många som möjligt ska alla webbgränssnitt baseras på dessa standarder – HTML, CSS, !JavaScript, SVG, XML, med flera. *Insticksprogram som till exempel Silverlight eller Flash ska inte användas.*

###HTML
[Riktlinjer för HTML](Granssnitt_Riktlinjer_for_HTML.md) innehåller riktlinjer för den uppmärkningskod (HTML eller XHTML) som används för att strukturera dokument och ge innehåll betydelse.

###CSS
[Riktlinjer för CSS](Granssnitt_Riktlinjer_for_CSS.md) innehåller riktlinjer för den stilmallskod (CSS) som används för att styra hur dokument presenteras.

###!JavaScript
[Riktlinjer för JavaScript](Granssnitt_Riktlinjer_for_JavaScript.md) innehåller riktlinjer för den skriptkod (!JavaScript) som används för att ge webblösningar utökad funktionalitet.

###RSS/XML
[Validering av nyhetsflöden](Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden.md) beskriver hur man validerar den kod (RSS i XML-format) som används för att tillhandahålla nyhetsflöden.

###Metadatainfogning (HTML/XHTML samt RSS/XML)
[Kvalitetssäkring av metadatainfogning](Granssnitt_Kvalitetssakring_av_metadatainfogning.md) innehåller riktlinjer för infogning av metadata i HTML/XHTML-dokument samt i nyhetsflöden.

###Teknisk tillgänglighet
All gränssnittskod som används i webblösningar ska följa gällande riktlinjer för tillgänglighet enligt [WCAG 2.0](http://www.w3.org/TR/WCAG20/). Se även [http://www.webbriktlinjer.se/ Vägledning för webbutveckling], för närvarande under utveckling på [http://beta.webbriktlinjer.se/ Betaversion av vägledning för webbutveckling].

Hur man kan kontrollera hur väl en webblösning följer delar av dessa riktlinjer beskrivs närmare i [Utvärdering av teknisk tillgänglighet](Granssnitt_Utvardering_av_teknisk_tillganglighet.md).

### Mobilwebb 
[Riktlinjer för mobila webbplatser](Granssnitt_Riktlinjer_For_Mobila_Webbplatser.md) innehåller riktlinjer för utveckling av webblösningar som är anpassade för användning på mobiltelefoner och andra enheter med liten skärm eller pekskärm.

### Krav på webbläsare 
[Krav på webbläsare](Granssnitt_Krav_pa_webblasare.md) beskriver vilka krav som ställs på webbläsare för att de ska erhålla full funktionalitet och presentationskvalitet, samt exempel på aktuella webbläsare som lever upp till dessa krav.

### Prestanda 
Riktlinjer som syftar till att optimera webblösningars gränssnittsprestanda.

  * [Introduktion till  webboptimering](Introduktion_till_webboptimering.md)
  * [Gränssnitt Riktlinjer för webboptimering](Riktlinjer_for_webboptimering.md)
  * [Gränssnitt_checklista för webboptimering](Checklista_for_webb.md)
