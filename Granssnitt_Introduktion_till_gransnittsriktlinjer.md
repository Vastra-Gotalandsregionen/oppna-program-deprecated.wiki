#Introduktion till Gränssnittsriktlinjer

##Sammanfattning
_Detta dokument ger en Introduktion till de dokument som beskriver de krav som ställs på gränssnittskod (HTML/XHTML, CSS, JavaScript, RSS/XML) för webblösningar._

_Dokumentets målgrupp är i första hand beställare som vill kvalitetskontrollera leveranser samt utvecklare och leverantörer som vill kontrollera att det de levererar håller önskad kvalitet. Relativt goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed. Därför finns ett antal dokument som beskriver vilka specifikationer som är aktuella, ger råd om hur man skriver gränssnittskod som fungerar på så många plattformar och för så många användare som möjligt, samt visar hur man kan kvalitetstesta sin kod.

##Riktlinjernas syfte
Riktlinjerna har följande huvudsyften:

  * Att säkerställa kvaliteten på den kod som når slutanvändarens webbläsare med avseende på allmän kodkvalitet, plattformsoberoende och teknisk tillgänglighet.
  * Att underlätta underhåll och snabba upp utveckling i projekt där olika utvecklare deltar krävs att man har en gemensam grund för den kod man skriver.

##Översikt av riktlinjedokument

Det som tas upp av gränssnittsriktlinjer inom öppna program berör öppna standarder, det som ofta kallas för [Open Web Platform](http://en.wikipedia.org/wiki/Open_Web_Platform ). För att nå så många som möjligt ska alla webbgränssnitt baseras på dessa standarder ñ HTML, CSS, JavaScript, SVG, XML, med flera. *Insticksprogram som till exempel Silverlight eller Flash ska inte användas.*

###HTML
[Riktlinjer för HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ) innehåller riktlinjer för den uppmärkningskod (HTML eller XHTML) som används för att strukturera dokument och ge innehåll betydelse.

På publika webbplatser bör HTML-koden följa [VGRs stilguides designmönster](http://vastra-gotalandsregionen.github.io/vgr-styleguide/components/) och de kodexempel som ges.

###CSS
[Riktlinjer för CSS](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_CSS ) innehåller riktlinjer för den stilmallskod (CSS) som används för att styra hur dokument presenteras.

På publika webbplatser bör CSS-koden följa [VGRs stilguides designmönster](http://vastra-gotalandsregionen.github.io/vgr-styleguide/components/) och de kodexempel som ges. Man _skall_ följa de [typografiska riktlinjerna i stilguiden](http://vastra-gotalandsregionen.github.io/vgr-styleguide/base/typography/).

###JavaScript
[Riktlinjer för JavaScript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) innehåller riktlinjer för den skriptkod (JavaScript) som används för att ge webblösningar utökad funktionalitet.

###RSS/XML
[Validering av nyhetsflöden](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ) beskriver hur man validerar den kod (RSS i XML-format) som används för att tillhandahålla nyhetsflöden.

RSS-källor som riktar sig till vanliga användare av webbplatsen ska märkas upp genom '[autodiscovery](http://www.rssboard.org/rss-autodiscovery)', det vill säga de ska läggas med i sidans head-element så de kan upptäckas automatiskt.

###Metadatainfogning (HTML/XHTML, RDFa samt RSS/XML)
[Kvalitetssäkring av metadatainfogning](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Kvalitetssakring_av_metadatainfogning ) innehåller riktlinjer för infogning av metadata och mikrodata i HTML/XHTML-dokument samt i nyhetsflöden.

###Teknisk tillgänglighet
All gränssnittskod som används i webblösningar ska följa gällande riktlinjer för tillgänglighet enligt [WCAG 2.0](http://www.w3.org/TR/WCAG20/ ). Se även [Vägledning för webbutveckling (webbriktlinjer.se)](http://www.webbriktlinjer.se/ ). När det gäller externa webbplatser är det som lägst WCAG 2.0 nivå AA som gäller enligt den [regionala beslutade prestandabudgeten](http://vastra-gotalandsregionen.github.io/vgr-styleguide/guidelines/prestandabudget/).

Hur man kan kontrollera hur väl en webblösning följer delar av dessa riktlinjer beskrivs närmare i [Utvärdering av teknisk tillgänglighet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Utvardering_av_teknisk_tillganglighet ).

### Mobilwebb 
Tidigare har en rekommendation funnits för att bygga mobila webbplatser. Dessa är nu arkiverade. Istället hänvisar vi till att följa designprincipen [responsiv webbdesign](https://sv.wikipedia.org/wiki/Responsiv_webbdesign) som allra lägst, och för publika webbplatser ska man dessutom följa mobile first (det vill säga designa från mobilanvändarens behov först).

### Krav på webbläsare 
[Krav på webbläsare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ) beskriver vilka krav som ställs på webbläsare för att de ska erhålla full funktionalitet och presentationskvalitet, samt exempel på aktuella webbläsare som lever upp till dessa krav.

### Prestanda 
Tidigare fanns specifika dokument om webbprestanda. De har nu ersatts av en så kallad prestandabudget (en del av VGRs stilguide). [Prestandabudgeten ska ses som riktlinje för de publika/externa webbplatser som inte har en egen prestandabudget dokumenterad](http://vastra-gotalandsregionen.github.io/vgr-styleguide/guidelines/prestandabudget/). Den tar upp krav på tillgänglighet, prestanda och gränssnittskvalitet i bred bemärkelse.

#### Deprecated om prestanda
  * [Introduktion till  webboptimering](https://github.com/Vastra-Gotalandsregionen/oppna-program/blob/gh-pages/deprecated/Introduktion_till_webboptimering.md)
  * [Gränssnitt Riktlinjer för webboptimering](https://github.com/Vastra-Gotalandsregionen/oppna-program/blob/gh-pages/deprecated/Riktlinjer_for_webboptimering.md )
  * [Gränssnitt_checklista för webboptimering](https://github.com/Vastra-Gotalandsregionen/oppna-program/blob/gh-pages/deprecated/Checklista_for_webb.md)
