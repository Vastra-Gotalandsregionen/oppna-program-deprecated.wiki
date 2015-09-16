



#Krav p� gr�nssnittskod

##Sammanfattning
_Detta dokument beskriver �vergripande de krav som st�lls p� den gr�nssnittskod (HTML/XHTML, CSS, !JavaScript/ECMAScript, RSS/XML) som anv�nds f�r webbl�sningar inom V�stra G�talandsregionen. Detaljerade beskrivningar av hur respektive kodtyp valideras och kvalitetskontrolleras finns i separata dokument._

_Dokumentets m�lgrupp best�r i f�rsta hand av best�llare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministrat�rer som vill kontrollera att det de levererar h�ller �nskad kvalitet. Relativt goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod som anv�nds f�r webbl�sningar �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed.

##Uppm�rkningskod (HTML/XHTML)
Den uppm�rkningskod som anv�nds f�r att strukturera dokument och ge inneh�ll betydelse skall validera enligt vald standard (HTML 4.01 Strict eller XHTML 1.0 Strict). Hur valideringen g�r till beskrivs n�rmare i [Riktlinjer f�r HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ).

##Stilmallskod (CSS)
Den stilmallskod (CSS) som anv�nds f�r att styra hur dokument presenteras skall validera enligt vald niv�, till exempel CSS 2.1 eller 3. Hur valideringen g�r till beskrivs n�rmare i [Riktlinjer f�r CSS](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_CSS ).

##!JavaScript/ECMAScript
Den skriptkod (!JavaScript/ECMAScript) som anv�nds f�r att ge en webbl�sning ut�kad funktionalitet skall kvalitetss�kras med hj�lp av de verktyg som finns beskrivna i [Riktlinjer f�r JavaScript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) samt funktionstestas i de webbl�sare som �r relevanta enligt [Krav p� webbl�sare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ).

##Nyhetsfl�den (RSS/XML)
Den kod (RSS i XML-format) som anv�nds f�r att tillhandah�lla nyhetsfl�den skall validera enligt vald standard (RSS 1.0 eller RSS 2.0). Hur valideringen g�r till beskrivs n�rmare i [Validering av nyhetsfl�den](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ).

##Metadatainfogning (HTML/XHTML samt RSS/XML)
Den metadata som infogas i HTML/XHTML-dokument samt i nyhetsfl�den skall infogas p� korrekt s�tt samt motsvara kraven p� ing�ende metadata. Hur kvalitetskontrollen g�r till beskrivs n�rmare i [Kvalitetss�kring av metadatainfogning](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Kvalitetssakring_av_metadatainfogning ).

##Teknisk tillg�nglighet
All gr�nssnittskod som anv�nds i webbl�sningar skall f�lja g�llande riktlinjer f�r tillg�nglighet enligt [WCAG 2.0](http://www.w3.org/TR/WCAG20/ ). V�gledningen 24-timmarswebben b�r ocks� fungera som ett st�d, trots att dess framtid i nul�get �r os�ker i och med att Verva har lagts ned. I begreppet teknisk tillg�nglighet ing�r ocks� att inga insticksprogram som Silverlight eller Flash ska kr�vas, utan l�sningar ska i st�llet f�rlita sig p� och anpassa sig efter webbl�sarnas st�d f�r webbstandarder.

Hur delar av dessa riktlinjer kontrolleras beskrivs n�rmare i [Utv�rdering av teknisk tillg�nglighet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Utvardering_av_teknisk_tillganglighet ).
