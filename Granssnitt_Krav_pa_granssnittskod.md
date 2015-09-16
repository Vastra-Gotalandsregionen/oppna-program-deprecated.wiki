



#Krav på gränssnittskod

##Sammanfattning
_Detta dokument beskriver övergripande de krav som ställs på den gränssnittskod (HTML/XHTML, CSS, !JavaScript/ECMAScript, RSS/XML) som används för webblösningar inom Västra Götalandsregionen. Detaljerade beskrivningar av hur respektive kodtyp valideras och kvalitetskontrolleras finns i separata dokument._

_Dokumentets målgrupp består i första hand av beställare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministratörer som vill kontrollera att det de levererar håller önskad kvalitet. Relativt goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed.

##Uppmärkningskod (HTML/XHTML)
Den uppmärkningskod som används för att strukturera dokument och ge innehåll betydelse skall validera enligt vald standard (HTML 4.01 Strict eller XHTML 1.0 Strict). Hur valideringen går till beskrivs närmare i [Riktlinjer för HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ).

##Stilmallskod (CSS)
Den stilmallskod (CSS) som används för att styra hur dokument presenteras skall validera enligt vald nivå, till exempel CSS 2.1 eller 3. Hur valideringen går till beskrivs närmare i [Riktlinjer för CSS](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_CSS ).

##!JavaScript/ECMAScript
Den skriptkod (!JavaScript/ECMAScript) som används för att ge en webblösning utökad funktionalitet skall kvalitetssäkras med hjälp av de verktyg som finns beskrivna i [Riktlinjer för JavaScript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) samt funktionstestas i de webbläsare som är relevanta enligt [Krav på webbläsare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ).

##Nyhetsflöden (RSS/XML)
Den kod (RSS i XML-format) som används för att tillhandahålla nyhetsflöden skall validera enligt vald standard (RSS 1.0 eller RSS 2.0). Hur valideringen går till beskrivs närmare i [Validering av nyhetsflöden](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ).

##Metadatainfogning (HTML/XHTML samt RSS/XML)
Den metadata som infogas i HTML/XHTML-dokument samt i nyhetsflöden skall infogas på korrekt sätt samt motsvara kraven på ingående metadata. Hur kvalitetskontrollen går till beskrivs närmare i [Kvalitetssäkring av metadatainfogning](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Kvalitetssakring_av_metadatainfogning ).

##Teknisk tillgänglighet
All gränssnittskod som används i webblösningar skall följa gällande riktlinjer för tillgänglighet enligt [WCAG 2.0](http://www.w3.org/TR/WCAG20/ ). Vägledningen 24-timmarswebben bör också fungera som ett stöd, trots att dess framtid i nuläget är osäker i och med att Verva har lagts ned. I begreppet teknisk tillgänglighet ingår också att inga insticksprogram som Silverlight eller Flash ska krävas, utan lösningar ska i stället förlita sig på och anpassa sig efter webbläsarnas stöd för webbstandarder.

Hur delar av dessa riktlinjer kontrolleras beskrivs närmare i [Utvärdering av teknisk tillgänglighet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Utvardering_av_teknisk_tillganglighet ).
