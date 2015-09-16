



#Riktlinjer f�r !JavaScript

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r kvalitetss�kring av !JavaScriptkod som exekveras i anv�ndarens webbl�sare samt rekommendationer kring val av JavaScriptramverk._

_Dokumentets m�lgrupp �r dels gr�nssnitts- och systemutvecklare som ska leverera webbl�sningar, dels best�llare som vill kvalitetskontrollera leveranser. Goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod som anv�nds f�r webbl�sningar �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed.

I detta dokument finns riktlinjer f�r progressive enhancement, val av JavaScriptramverk, allm�nna tips f�r att underl�tta underh�ll och samarbete vid utveckling, samt riktlinjer f�r kvalitetss�kring och testning av JavaScript.

H�r anv�nds den mer utbredda termen !JavaScript i st�llet f�r det standardiserade [ECMAScript](http://www.ecma-international.org/publications/standards/Ecma-262.htm ). !JavaScript �r kompatibelt med ECMAScript men tillhandah�ller ut�kad funktionalitet. F�r en detaljerad beskrivning av hur !JavaScript och ECMAScript f�rh�ller sig till varandra, se [://developer.mozilla.org/en/Core_JavaScript_1.5_Guide/JavaScript_Overview#JavaScript_and_the_ECMAScript_Specification JavaScript and the ECMAScript Specification](https) p� Mozilla Developer Center.

## Progressive enhancement 
N�r man anv�nder !JavaScript �r det viktigt att g�ra det enligt principen f�r [progressive enhancement](http://en.wikipedia.org/wiki/Progressive_enhancement ). Det inneb�r att man f�rst bygger en stabil grund som fungerar utan !JavaScript. Sedan anv�nder man !JavaScript f�r att f�rfina gr�nssnittet, g�ra det enklare och snabbare att anv�nda och tillf�ra funktionalitet som inte finns i HTML. Genom att g�ra detta f�r man i allm�nhet ett mer robust gr�nssnitt.

Det �r viktigt att f�rst� att detta inte inneb�r att man ska bygga tv� olika l�sningar. Det �r ocks� viktigt att f�rst� att interaktionen med applikationen inte beh�ver, eller kanske inte ens b�r, vara likadan utan JavaScript som med.

### �ven JavaScriptgenererad HTML-kod ska kvalitetss�kras 
JavaScript anv�nds ofta f�r att skapa eller �ndra HTML-kod, antingen vid sidladdning eller som en f�ljd av anv�ndarens interaktioner. Den resulterande koden � det som faktiskt anv�nds av webbl�saren och eventuella hj�lpmedel � har samma krav p� kvalitet och tillg�nglighet som all annan HTML-kod. Att kod genereras av JavaScript �r allts� inget "frikort" f�r att strunta de kvalitetskrav som 
finns i [Riktlinjer f�r HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ).

### Avancerade webbapplikationer f�r internt bruk 
F�r avancerade webbapplikationer som efterliknar eller ers�tter desktop-applikationer kan det ibland finnas sk�l att g�ra sig beroende av att JavaScript �r aktiverat i anv�ndarens webbl�sare. D�rf�r kan detta vara acceptabelt f�r webbapplikationer som ska anv�ndas i en kontrollerad milj� d�r man kan vara s�ker p� att anv�ndarna faktiskt har JavaScript p�slaget, till exempel p� ett intran�t eller inom en viss organisation.

�ven i dessa fall �r det dock ett starkt �nskem�l, men inte ett absolut krav, att grundfunktionalitet ska finnas utan JavaScript. Webbapplikationer som kr�ver JavaScript ska ge information om detta n�r st�d saknas.

### Publikt �tkomliga webbl�sningar 
F�r publikt �tkomliga webbl�sningar, s�rskilt s�dana som �r riktade mot allm�nheten, g�ller att grundfunktionalitet ska finnas �ven utan JavaScript.

## Bibliotek/ramverk f�r JavaScript 
F�r att underl�tta och snabba upp !JavaScriptprogrammering finns ett stort antal bibliotek och ramverk f�r !JavaScript. De allra flesta �r open source och kostnadsfria att anv�nda.

!JavaScriptbibliotek har b�de f�r- och nackdelar som det �r viktigt att vara medveten om.

F�rdelar:

  * Snabbar upp rutinm�ssiga delar av utvecklingen
  * Hj�lper till att hantera skillnader i hur olika webbl�sare hanterar delar av !JavaScriptspr�ket
  * Tillhandah�ller funktionalitet som kan ta l�ng tid att utveckla sj�lv

Nackdelar:

  * Abstraherar delar av koden, vilket kan g�ra det sv�rare att fels�ka
  * Kan locka till �veranv�ndning, vilket kan leda till sv�ranv�nda, otillg�ngliga och l�ngsamma webbl�sningar
  * Kan leda till att !JavaScriptkod skrivs med en syntax som inte liknar normal !JavaScript, vilket g�r det sv�rare f�r utvecklare som inte �r bekanta med ett visst bibliotek att s�tta sig in i n�gon annans kod

Sammantaget v�ger f�rdelarna �ver, s� !JavaScriptbibliotek b�r anv�ndas d�r det �r befogat, det vill s�ga d�r det snabbar upp och f�renklar utvecklingen av webbl�sningar som kan g�ras mer anv�ndbara med hj�lp av !JavaScript.

Inom �ppna program anv�nds i huvudsak tv� olika JavaScriptramverk: [YUI](http://yuilibrary.com/ ) (ofta tillsammans med [Alloy](http://alloy.liferay.com/ )) och [jQuery](http://jquery.com/ ). De �r i stora drag likv�rdiga funktionellt, s� vilket som b�r anv�ndas beror p� applikationsomr�det och hur utvecklingsgruppen �r sammansatt. D�rf�r g�ller f�ljande tumregel:

jQuery (samt [jQuery UI](http://jqueryui.com/ ) och [jQuery Mobile](http://jquerymobile.com/ ) d�r behovet finns) �r f�rstahandsval f�r publika webbtj�nster som inte �r byggda p� Liferay. YUI (samt Alloy) b�r anv�ndas f�r tj�nster som bygger p� Liferay (d�r YUI + Alloy redan anv�nds) och kan anv�ndas d�r det av andra anledningar faller sig naturligt. D�remot ska man s� l�ngt det �r m�jligt undvika att anv�nda b�da ramverken i samma projekt.

En stor anledning till att jQuery �r f�rstahandsval f�r publika webbtj�nster som inte �r byggda p� Liferay �r att det finns betydligt fler gr�nssnitts- och webbutvecklare som �r v�l insatta i hur man anv�nder det �n YUI.

### Versioner 

Om inga beroenden till specifika versioner finns b�r man utg� fr�n den senaste versionen av respektive ramverk vid nyutveckling.

###Plugins
Till b�de YUI och jQuery, men kanske s�rskilt till jQuery, finns m�nga plugins som ger ut�kad funktionalitet. Det �r naturligtvis bra att det finns f�rdig kod som man kan anv�nda, men tyv�rr h�ller m�nga tredjepartsplugins en l�g kvalitetsniv�, framf�rallt n�r det g�ller tillg�nglighet. D�rf�r m�ste man innan man anv�nder en plugin unders�ka att den uppfyller f�ljande grundl�ggande krav:

  * Funktionaliteten ska vara anv�ndbar och begriplig �ven f�r personer som inte anv�nder mus
  * Det ska finnas alternativ f�r webbl�sare som har JavaScript inaktiverat
  * Pluginen ska vara _unobtrusive_, allts� inte kr�va till�gg i HTML-koden som orsakar problem eller f�rvirring n�r JavaScript saknas
  * Funktionaliteten ska vara sk�rml�sarv�nlig

##Allm�nna riktlinjer
H�r f�ljer ett antal allm�nna riktlinjer som dels underl�ttar underh�ll, dels g�r det enklare att uppn� ett fullgott resultat.

###Kommentarer
Anv�nd g�rna JSDoc-syntax f�r att kommentera !JavaScript. JSDoc �r ett verktyg som anv�nder kommentarer i !JavaScript f�r att generera en HTML-fil med dokumentation av scriptet. Mer information om JSDoc finns p� [jsdoc-toolkit - A documentation generator for JavaScript](https://github.com/Vastra-Gotalandsregionen//jsdoc-toolkit/ ).
 
H�r �r ett exempel p� hur JSDoc-syntax ser ut:


    /**
     * Sets a cookie.
     * @param {String} name The name of the cookie to set.
     * @param {String} value The value of the cookie.
     * @param {Integer} expires Number of days until the cookie expires.
     * @param {String} path The path for which the cookie is valid.
     * @param {String} domain The domain name for which the cookie is valid.
     * @param {Boolean} secure Whether or not the cookie is secure.
     */
    function setCookie(name, value, expires, path, domain, secure) {
        ...
    }
    

F�rutom att det underl�ttar skapandet av dokumentation uppmuntrar JSDoc �ven till kommentering av funktioner, vilket underl�ttar vid framtida underh�ll och �verl�mning till andra utvecklare.

###Skrivregler
Precis som f�r �vrig kod underl�ttar det samarbete och underh�ll om alla anv�nder samma skrivregler. En upps�ttning konventioner som man kan utg� ifr�n �r de som finns i dokumentet [Code Conventions for the JavaScript Programming Language](http://javascript.crockford.com/code.html ).

###G�r ingen interaktion beroende av mus
Ett mycket vanligt misstag vid implementering av !JavaScriptl�sningar �r att skapa interaktivitet som kr�ver mus. Anv�ndare som endast anv�nder tangentbordet f�r att navigera flyttar oftast inte muspekaren, utan flyttar i st�llet tangentbordsfokus genom att tabba sig fram eller med hj�lp av andra kortkommandon. Det inneb�r att de endast kan interagera med element som kan f� tangentbordsfokus, det vill s�ga l�nkar och formul�rkontroller.

Att g�ra funktionalitet beroende av mus, till exempel drag-and-drop utan tangentbordsalternativ, inneb�r d�rf�r stora tillg�nglighetsproblem och f�r ej f�rekomma.

###G�r inga antaganden om HTML-kod
Skriv inte program som f�ruts�tter att ett visst HTML-element finns i dokumentet. Kontrollera f�rst att det verkligen finns. Anta att ett script ska l�gga p� eventhanterare p� tv� l�nkar med olika id:n. D� kan man anta att elementen finns och skriva s� h�r:


    var linkA = document.getElementById('linkA');
    var linkB = document.getElementById('linkB');
    linkA.onclick = alert('linkA');
    linkB.onclick = alert('linkB');
    

Problemet med det �r att om antingen `addLang` eller `removeLang` inte finns kommer det att ge ett fel vid k�rningen. Ett b�ttre s�tt �r att f�rst kontrollera att elementen faktiskt finns i det aktuella dokumentet:


    var linkA = document.getElementById('linkA');
    var linkB = document.getElementById('linkB');
    if (!linkA || !linkB) { return; }
    linkA.onclick = alert('linkA');
    linkB.onclick = alert('linkB');
    

Om n�got av elementen inte finns i dokumentet avbryts scriptet innan det f�rs�ker anropa elementen, och inget fel uppst�r.

I m�nga fall �r det att f�redra att l�ta skriptet sj�lv skapa en del av den HTML-struktur det beh�ver.

### L�gg all kod i externa filer 
S� l�ngt som m�jligt b�r man str�va efter att l�gga JavaScriptkod i externa filer f�r att g�ra den cachebar. I vissa fall kan man dock beh�va l�gga vissa initieringsanrop direkt i `script`-element.

## Syntaxverifiering och testning 
Att validera !JavaScript �r inte lika rakt p� sak som att validera HTML eller CSS, men det finns verktyg f�r syntaxverifiering som �r utm�rkta hj�lpmedel f�r att hitta felaktigheter och potentiella k�llor till buggar.

Ut�ver att verifiera att man har anv�nt korrekt syntax beh�ver man ocks� genomf�ra funktionstester i webbl�sare.

### Syntaxverifiering 
F�r att verifiera !JavaScriptsyntax kan man anv�nda "lint checkers" som rapporterar kodsekvenser som kan misst�nkas skapa problem och kontrollerar att man f�ljer syntaxregler. Det finns olika s�dana, och en del utvecklingsverktyg har den typen av funktionalitet inbyggd eller tillg�nglig som till�gg. Det �r sv�rt att rekommendera en specifik lint checker f�re n�gon annan � det viktigaste �r att man anv�nder n�got s�dant verktyg n�r man utvecklar.

Om man inte har m�jlighet att verifiera JavaScript direkt i sin texteditor eller IDE kan man anv�nda webbaserade verktyg. H�r �r tv� exempel:

  * [JSLint](http://www.jslint.com/ ) best�r av ett textinmatningsf�lt som man klistrar in koden som ska verifieras i. Se [JSLint Options](http://www.jslint.com/lint.html#options ) f�r vilka inst�llningar man kan g�ra f�r att styra hur h�rd kontrollen som g�rs �r.
  * [JavaScript Lint](http://www.javascriptlint.com/ ) har �ven det ett textinmatningsf�lt d�r man klistrar in sin kod, men verktyget finns �ven som ett frist�ende program.

###Webbl�sarbaserade verktyg
N�r man fels�ker JavaScript i webbl�saren finns det verktyg som kan underl�tta mycket. De flesta webbl�sare har numera mycket bra verktyg inbyggda � i senare versioner har Internet Explorer, Chrome, Safari och Opera det.

####Firebug (Firefox)
[Firefox](http://www.mozilla.com/firefox/ ) har inget inbyggt utvecklarverktyg, men i st�llet finns till�gget [Firebug](http://www.getfirebug.com/ ), som bland annat inneh�ller en !JavaScript-debugger och visar eventuella !JavaScriptfel i en konsoll.

###Funktionstest i webbl�sare
Att inga problem rapporteras n�r man verifierar sin !JavaScriptsyntax och att inga fel visas i webbl�sarens felkonsoll inneb�r inte n�dv�ndigtvis att skriptet kommer att fungera som det �r t�nkt. D�rf�r �r funktionstest i de webbl�sare som �r aktuella enligt dokumentet [Krav p� webbl�sare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ) ett viktigt komplement.

###Tolkning av resultaten
Verktygen f�r syntaxverifiering kan beroende p� inst�llningar vara mycket strikta i sin syntaxtolkning, vilket medf�r att de rapporterar viss till�ten syntax som problem. Det finns anledningar till att de g�r det, s� m�let b�r vara att �tg�rda alla rapporterade problem. Verktygen tillhandah�ller ocks� dokumentation som f�rklarar varf�r de anser syntaxen vara ett problem eller ett potentiellt problem.

Vid funktionstest i webbl�sare skall full funktionalitet erh�llas i de webbl�sare som anges i dokumentet [Krav p� webbl�sare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ). Inga k�rningsfel ska heller visas i !JavaScriptkonsollen i de testade webbl�sarna.

###�tg�rdande av fel
Om n�got av verktygen rapporterar att !JavaScriptkoden inneh�ller fel eller potentiella fel, eller om exekveringsfel uppst�r i n�gon av de aktuella webbl�sarna, skall det �tg�rdas. Eftersom fel kan ge upphov till f�ljdfel �r det l�mpligt att b�rja med att �tg�rda det f�rsta felet f�r att d�refter testa igen. Proceduren upprepas tills inga fel �terst�r.

##Referenser
  1.  ECMAScript: http://www.ecma-international.org/publications/standards/Ecma-262.htm
  1.  !JavaScript and the ECMAScript Specification: https://developer.mozilla.org/en/Core_JavaScript_1.5_Guide/JavaScript_Overview#JavaScript_and_the_ECMAScript_Specification
  1.  JSLint: http://www.jslint.com/
  1.  !JavaScript Lint: http://www.javascriptlint.com/
  1.  Firefox: http://www.mozilla.com/firefox/
  1.  Firebug: http://www.getfirebug.com/
  1.  jQuery http://jquery.com/
  1.  YUI: http://yuilibrary.com/
  1.  Alloy: http://alloy.liferay.com/
