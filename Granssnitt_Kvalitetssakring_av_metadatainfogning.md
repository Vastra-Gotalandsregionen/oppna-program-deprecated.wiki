# Kvalitetssäkring av metadatainfogning

##Sammanfattning
_Detta dokument innehåller riktlinjer för kvalitetssäkring av metadata i HTML/XHTML-dokument och nyhetsflöden. Dokumentet beskriver dels hur den uppmärkningskod som används för att infoga metadata valideras, dels hur kontrollen av att rätt metadataelement används går till._

_Dokumentets målgrupp består i första hand av beställare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministratörer som vill kontrollera att det de levererar håller önskad kvalitet. Relativt goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed.

Det finns olika sätt att infoga metadata i HTML/XHTML-dokument (hädanefter avses båda formaten när HTML nämns om inget annat anges). Den metod som rekommenderas i första hand är att använda meta-element i HTML-dokumentens head-element för att infoga metadata enligt [Dublin Core](http://dublincore.org/ ). Detta för att sätta metadata på dokumentnivå.

För att infoga metadata på komponentnivå, det vill säga på en enskild del av en sidas innehåll, ska tekniken RDFa användas. Om man inte redan använder annan teknik ska det följa mikrodata-standarden [Schema.org](http://Schema.org) som erbjuder standardiserad taggning för kalenderhändelser, kontaktuppgifter och mycket mer.

##Onlinetjänster för syntaxvalidering
För att verifiera att den metadata som används följer syntaxregler för det aktuella uppmärkningsspråket (HTML eller XML) finns två gratistjänster på W3C:s webbplats.

###W3C:s tjänst för validering av uppmärkningskod
[W3C:s HTML-validerare](http://validator.w3.org/ ) kontrollerar att korrekt syntax används för de meta-element som innehåller metadata. Utförligare beskrivning av verktyget finns i dokumentet [Riktlinjer för HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ).

###W3C:s tjänst för validering av nyhetsflöden
[W3C:s nyhetsflödesvaliderare](http://validator.w3.org/feed/ ) kontrollerar att korrekt syntax används för att beskriva metadata i nyhetsflöden. Utförligare beskrivning av verktyget finns i dokumentet [Validering av nyhetsflöden](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ).

##Validering av använda metadataelement
Alla webblösningar inom Öppna program ska använda sig av Dublin Cores metadataelement för att beskriva informationsresurser.

Följande element är obligatoriska:

<table>
<thead>
<tr align#"left" valign"top"><th>Element</th><th>Delelement</th><th>Ansvarig</th></tr>
</thead>
<tbody>
<tr align#"left" valign"top"><td>title (titel)</td><td></td><td>Redaktör</td></tr>
<tr align#"left" valign"top"><td>creator (upphovsman)</td><td></td><td>System + redaktör</td></tr>
<tr align#"left" valign"top"><td>subject (ämne)</td><td></td><td>Redaktör</td></tr>
<tr align#"left" valign"top"><td>description (beskrivning)</td><td></td><td>Redaktör</td></tr>
<tr align#"left" valign"top"><td>publisher (utgivare)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>contributor (medarbetare)</td><td></td><td>Redaktör</td></tr>
<tr align#"left" valign"top"><td>date (datum)</td><td>created (skapad)</td><td>System</td></tr>
<tr align#"left" valign"top"><td></td><td>issued (utgiven)</td><td>System</td></tr>
<tr align#"left" valign"top"><td></td><td>modified (modifierad)</td><td>System</td></tr>
<tr align#"left" valign"top"><td>type (resurstyp)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>format (format)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>identifier (identifikator)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>language (språk)</td><td></td><td>System + redaktör</td></tr>
<tr align#"left" valign"top"><td>rights (rättigheter)</td><td></td><td>System + redaktör</td></tr>
</tbody>
</table>

Utöver dessa kan även andra element och delelement från Dublin Core användas vid behov.
För en mer utförlig beskrivning av vad respektive element och delelement kan innehålla, se [Dublin Core Metadata Element Set, Version 1.1](http://dublincore.org/documents/dces/ ).

###Online-verktyg
Kontroll av att metadataelement används på rätt sätt måste göras manuellt. Dock finns på UKOLNs webbplats ett antal verktyg som kan underlätta vid skapande såväl som vid kontroll av metadata:

  * [DC-dot, Dublin Core metadata editor](http://www.ukoln.ac.uk/metadata/dcdot/ ) är ett verktyg som kan användas både för att skapa den XHTML som behövs för att infoga metadata och för att validera att de element som uppges vara Dublin Core verkligen ingår i DCMES
  * [dcmeta](http://www.ukoln.ac.uk/metadata/dcmeta/ ) är ett mer avancerat verktyg som använder XSLT för att extrahera och validera metadata
  * [Dublin Core Assistant](http://www.ukoln.ac.uk/metadata/dcassist/ ) är ett JavaScriptbaserat verktyg som tillhandahåller stöd vid inmatning av metadata enligt Dublin Core
  * [Googles Structured data testing tool](https://developers.google.com/structured-data/testing-tool/) används lämpligen för att kontrollera att uppmärkning med Schema.org är tillräcklig för externa sökmotorer

###Tillägg till webbläsare
[Mozilla Firefox Dublin Core Viewer Extension](http://www.splintered.co.uk/experiments/73/ ) är ett tilläggsprogram till Firefox som visar en ikon i statusraden när sidan man besöker innehåller metadata i Dublin Core-format. När man klickar på ikonen visas ett fönster med all metadata.

##Tolkning av resultaten
Om någon av W3C:s validerare rapporterar syntaxfel behöver en manuell kontroll göras för att fastställa om syntaxfelet eller felen är relaterade till infogandet av metadata.

Manuell kontroll krävs för att avgöra om något obligatoriskt element saknas.

##Åtgärdande av fel

###Felaktig syntax
Syntaxfel skall åtgärdas enligt instruktioner i det dokument som berör aktuell uppmärkningskod, antingen [Riktlinjer för HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ) eller [Validering av nyhetsflöden](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ).

###Frånvaro av obligatoriska element
Alla obligatoriska metadataelement ska finnas i samtliga dokument. Om obligatoriska metadataelement saknas faller ansvaret för att åtgärda felet antingen på ansvarig redaktör, på systemförvaltaren, eller på båda. Se tabellen över obligatoriska metadataelement i detta dokument.

###Felaktiga element eller värden
Om felaktiga namn används för metadataelement är systemförvaltaren ansvarig för att åtgärda felet. Om felaktiga värden används faller ansvaret för att åtgärda felet antingen på ansvarig redaktör, på systemförvaltaren, eller på båda. Se tabellen över obligatoriska metadataelement i detta dokument.

##Referenser
  1.  Dublin Core: http://dublincore.org/
  2.  W3C Markup Validation Service: http://validator.w3.org/
  3.  W3C Feed Validation Service: http://validator.w3.org/feed/
  4.  Dublin Core Metadata Element Set, Version 1.1: http://dublincore.org/documents/dces/
  5.  DC-dot, Dublin Core metadata editor: http://www.ukoln.ac.uk/metadata/dcdot/
  6.  dcmeta: http://www.ukoln.ac.uk/metadata/dcmeta/
  7.  Dublin Core Assistant: http://www.ukoln.ac.uk/metadata/dcassist/
  8.  Mozilla Firefox Dublin Core Viewer Extension: http://www.splintered.co.uk/experiments/73/
  9.  Rdf In Html: http://research.talis.com/2005/erdf/wiki/Main/RdfInHtml
  10.  RDF in HTML: Approaches: http://infomesh.net/2002/rdfinhtml/
  11.  Expressing Dublin Core in HTML/XHTML meta and link elements: http://www.dublincore.org/documents/dcq-html/
  12.  Approaches To Validation Of Dublin Core Metadata Embedded In (X)HTML Documents: http://www2003.org/cdrom/papers/poster/p109/p109-kelly.html
