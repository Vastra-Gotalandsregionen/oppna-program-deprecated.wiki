



# Kvalitetss�kring av metadatainfogning

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r kvalitetss�kring av metadata i HTML/XHTML-dokument och nyhetsfl�den. Dokumentet beskriver dels hur den uppm�rkningskod som anv�nds f�r att infoga metadata valideras, dels hur kontrollen av att r�tt metadataelement anv�nds g�r till._

_Dokumentets m�lgrupp best�r i f�rsta hand av best�llare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministrat�rer som vill kontrollera att det de levererar h�ller �nskad kvalitet. Relativt goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod som anv�nds f�r webbl�sningar �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed.

Det finns olika s�tt att infoga metadata i HTML/XHTML-dokument (h�danefter avses b�da formaten n�r HTML n�mns om inget annat anges). Den metod som rekommenderas i f�rsta hand �r att anv�nda meta-element i HTML-dokumentens head-element f�r att infoga metadata enligt [Dublin Core](http://dublincore.org/ ).

Att infoga RDF i HTML �r komplicerat och det finns ingen perfekt metod f�r det. Om RDF �r n�dv�ndigt f�r att beskriva en resurs �r den s�kraste metoden att l�nka till en separat RDF-fil med hj�lp av ett link-element.

##Onlinetj�nster f�r syntaxvalidering
F�r att verifiera att den metadata som anv�nds f�ljer syntaxregler f�r det aktuella uppm�rkningsspr�ket (HTML eller XML) finns tv� gratistj�nster p� W3C:s webbplats.

###W3C:s tj�nst f�r validering av uppm�rkningskod
[W3C:s HTML-validerare](http://validator.w3.org/ ) kontrollerar att korrekt syntax anv�nds f�r de meta-element som inneh�ller metadata. Utf�rligare beskrivning av verktyget finns i dokumentet [Riktlinjer f�r HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ).

###W3C:s tj�nst f�r validering av nyhetsfl�den
[W3C:s nyhetsfl�desvaliderare](http://validator.w3.org/feed/ ) kontrollerar att korrekt syntax anv�nds f�r att beskriva metadata i nyhetsfl�den. Utf�rligare beskrivning av verktyget finns i dokumentet [Validering av nyhetsfl�den](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ).

##Validering av anv�nda metadataelement
Alla webbl�sningar inom �ppna program ska anv�nda sig av Dublin Cores metadataelement f�r att beskriva informationsresurser.

F�ljande element �r obligatoriska:

<table>
<thead>
<tr align#"left" valign"top"><th>Element</th><th>Delelement</th><th>Ansvarig</th></tr>
</thead>
<tbody>
<tr align#"left" valign"top"><td>title (titel)</td><td></td><td>Redakt�r</td></tr>
<tr align#"left" valign"top"><td>creator (upphovsman)</td><td></td><td>System + redakt�r</td></tr>
<tr align#"left" valign"top"><td>subject (�mne)</td><td></td><td>Redakt�r</td></tr>
<tr align#"left" valign"top"><td>description (beskrivning)</td><td></td><td>Redakt�r</td></tr>
<tr align#"left" valign"top"><td>publisher (utgivare)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>contributor (medarbetare)</td><td></td><td>Redakt�r</td></tr>
<tr align#"left" valign"top"><td>date (datum)</td><td>created (skapad)</td><td>System</td></tr>
<tr align#"left" valign"top"><td></td><td>issued (utgiven)</td><td>System</td></tr>
<tr align#"left" valign"top"><td></td><td>modified (modifierad)</td><td>System</td></tr>
<tr align#"left" valign"top"><td>type (resurstyp)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>format (format)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>identifier (identifikator)</td><td></td><td>System</td></tr>
<tr align#"left" valign"top"><td>language (spr�k)</td><td></td><td>System + redakt�r</td></tr>
<tr align#"left" valign"top"><td>rights (r�ttigheter)</td><td></td><td>System + redakt�r</td></tr>
</tbody>
</table>

Ut�ver dessa kan �ven andra element och delelement fr�n Dublin Core anv�ndas vid behov.
F�r en mer utf�rlig beskrivning av vad respektive element och delelement kan inneh�lla, se [Dublin Core Metadata Element Set, Version 1.1](http://dublincore.org/documents/dces/ ).

###Online-verktyg
Kontroll av att metadataelement anv�nds p� r�tt s�tt m�ste g�ras manuellt. Dock finns p� UKOLNs webbplats ett antal verktyg som kan underl�tta vid skapande s�v�l som vid kontroll av metadata:

  * [DC-dot, Dublin Core metadata editor](http://www.ukoln.ac.uk/metadata/dcdot/ ) �r ett verktyg som kan anv�ndas b�de f�r att skapa den XHTML som beh�vs f�r att infoga metadata och f�r att validera att de element som uppges vara Dublin Core verkligen ing�r i DCMES
  * [dcmeta](http://www.ukoln.ac.uk/metadata/dcmeta/ ) �r ett mer avancerat verktyg som anv�nder XSLT f�r att extrahera och validera metadata
  * [Dublin Core Assistant](http://www.ukoln.ac.uk/metadata/dcassist/ ) �r ett JavaScriptbaserat verktyg som tillhandah�ller st�d vid inmatning av metadata enligt Dublin Core

###Till�gg till webbl�sare
[Mozilla Firefox Dublin Core Viewer Extension](http://www.splintered.co.uk/experiments/73/ ) �r ett till�ggsprogram till Firefox som visar en ikon i statusraden n�r sidan man bes�ker inneh�ller metadata i Dublin Core-format. N�r man klickar p� ikonen visas ett f�nster med all metadata.

##Tolkning av resultaten
Om n�gon av W3C:s validerare rapporterar syntaxfel beh�ver en manuell kontroll g�ras f�r att fastst�lla om syntaxfelet eller felen �r relaterade till infogandet av metadata.

Manuell kontroll kr�vs f�r att avg�ra om n�got obligatoriskt element saknas.

##�tg�rdande av fel

###Felaktig syntax
Syntaxfel skall �tg�rdas enligt instruktioner i det dokument som ber�r aktuell uppm�rkningskod, antingen [Riktlinjer f�r HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ) eller [Validering av nyhetsfl�den](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_validering_av_nyhetsfloden ).

###Fr�nvaro av obligatoriska element
Alla obligatoriska metadataelement ska finnas i samtliga dokument. Om obligatoriska metadataelement saknas faller ansvaret f�r att �tg�rda felet antingen p� ansvarig redakt�r, p� systemf�rvaltaren, eller p� b�da. Se tabellen �ver obligatoriska metadataelement i detta dokument.

###Felaktiga element eller v�rden
Om felaktiga namn anv�nds f�r metadataelement �r systemf�rvaltaren ansvarig f�r att �tg�rda felet. Om felaktiga v�rden anv�nds faller ansvaret f�r att �tg�rda felet antingen p� ansvarig redakt�r, p� systemf�rvaltaren, eller p� b�da. Se tabellen �ver obligatoriska metadataelement i detta dokument.

##Referenser
  1.  Dublin Core: http://dublincore.org/
  1.  W3C Markup Validation Service: http://validator.w3.org/
  1.  W3C Feed Validation Service: http://validator.w3.org/feed/
  1.  Dublin Core Metadata Element Set, Version 1.1: http://dublincore.org/documents/dces/
  1.  DC-dot, Dublin Core metadata editor: http://www.ukoln.ac.uk/metadata/dcdot/
  1.  dcmeta: http://www.ukoln.ac.uk/metadata/dcmeta/
  1.  Dublin Core Assistant: http://www.ukoln.ac.uk/metadata/dcassist/
  1.  Mozilla Firefox Dublin Core Viewer Extension: http://www.splintered.co.uk/experiments/73/
  1.  Rdf In Html: http://research.talis.com/2005/erdf/wiki/Main/RdfInHtml
  1.  RDF in HTML: Approaches: http://infomesh.net/2002/rdfinhtml/
  1.  Expressing Dublin Core in HTML/XHTML meta and link elements: http://www.dublincore.org/documents/dcq-html/
  1.  Approaches To Validation Of Dublin Core Metadata Embedded In (X)HTML Documents: http://www2003.org/cdrom/papers/poster/p109/p109-kelly.html
