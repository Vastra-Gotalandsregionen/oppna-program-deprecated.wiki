



#Riktlinjer för !JavaScript

##Sammanfattning
_Detta dokument innehåller riktlinjer för kvalitetssäkring av !JavaScriptkod som exekveras i användarens webbläsare samt rekommendationer kring val av JavaScriptramverk._

_Dokumentets målgrupp är dels gränssnitts- och systemutvecklare som ska leverera webblösningar, dels beställare som vill kvalitetskontrollera leveranser. Goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed.

I detta dokument finns riktlinjer för progressive enhancement, val av JavaScriptramverk, allmänna tips för att underlätta underhåll och samarbete vid utveckling, samt riktlinjer för kvalitetssäkring och testning av JavaScript.

Här används den mer utbredda termen !JavaScript i stället för det standardiserade [ECMAScript](http://www.ecma-international.org/publications/standards/Ecma-262.htm ). !JavaScript är kompatibelt med ECMAScript men tillhandahåller utökad funktionalitet. För en detaljerad beskrivning av hur !JavaScript och ECMAScript förhåller sig till varandra, se [://developer.mozilla.org/en/Core_JavaScript_1.5_Guide/JavaScript_Overview#JavaScript_and_the_ECMAScript_Specification JavaScript and the ECMAScript Specification](https) på Mozilla Developer Center.

## Progressive enhancement 
När man använder !JavaScript är det viktigt att göra det enligt principen för [progressive enhancement](http://en.wikipedia.org/wiki/Progressive_enhancement ). Det innebär att man först bygger en stabil grund som fungerar utan !JavaScript. Sedan använder man !JavaScript för att förfina gränssnittet, göra det enklare och snabbare att använda och tillföra funktionalitet som inte finns i HTML. Genom att göra detta får man i allmänhet ett mer robust gränssnitt.

Det är viktigt att förstå att detta inte innebär att man ska bygga två olika lösningar. Det är också viktigt att förstå att interaktionen med applikationen inte behöver, eller kanske inte ens bör, vara likadan utan JavaScript som med.

### Även JavaScriptgenererad HTML-kod ska kvalitetssäkras 
JavaScript används ofta för att skapa eller ändra HTML-kod, antingen vid sidladdning eller som en följd av användarens interaktioner. Den resulterande koden – det som faktiskt används av webbläsaren och eventuella hjälpmedel – har samma krav på kvalitet och tillgänglighet som all annan HTML-kod. Att kod genereras av JavaScript är alltså inget "frikort" för att strunta de kvalitetskrav som 
finns i [Riktlinjer för HTML](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_HTML ).

### Avancerade webbapplikationer för internt bruk 
För avancerade webbapplikationer som efterliknar eller ersätter desktop-applikationer kan det ibland finnas skäl att göra sig beroende av att JavaScript är aktiverat i användarens webbläsare. Därför kan detta vara acceptabelt för webbapplikationer som ska användas i en kontrollerad miljö där man kan vara säker på att användarna faktiskt har JavaScript påslaget, till exempel på ett intranät eller inom en viss organisation.

Även i dessa fall är det dock ett starkt önskemål, men inte ett absolut krav, att grundfunktionalitet ska finnas utan JavaScript. Webbapplikationer som kräver JavaScript ska ge information om detta när stöd saknas.

### Publikt åtkomliga webblösningar 
För publikt åtkomliga webblösningar, särskilt sådana som är riktade mot allmänheten, gäller att grundfunktionalitet ska finnas även utan JavaScript.

## Bibliotek/ramverk för JavaScript 
För att underlätta och snabba upp !JavaScriptprogrammering finns ett stort antal bibliotek och ramverk för !JavaScript. De allra flesta är open source och kostnadsfria att använda.

!JavaScriptbibliotek har både för- och nackdelar som det är viktigt att vara medveten om.

Fördelar:

  * Snabbar upp rutinmässiga delar av utvecklingen
  * Hjälper till att hantera skillnader i hur olika webbläsare hanterar delar av !JavaScriptspråket
  * Tillhandahåller funktionalitet som kan ta lång tid att utveckla själv

Nackdelar:

  * Abstraherar delar av koden, vilket kan göra det svårare att felsöka
  * Kan locka till överanvändning, vilket kan leda till svåranvända, otillgängliga och långsamma webblösningar
  * Kan leda till att !JavaScriptkod skrivs med en syntax som inte liknar normal !JavaScript, vilket gör det svårare för utvecklare som inte är bekanta med ett visst bibliotek att sätta sig in i någon annans kod

Sammantaget väger fördelarna över, så !JavaScriptbibliotek bör användas där det är befogat, det vill säga där det snabbar upp och förenklar utvecklingen av webblösningar som kan göras mer användbara med hjälp av !JavaScript.

Inom Öppna program används i huvudsak två olika JavaScriptramverk: [YUI](http://yuilibrary.com/ ) (ofta tillsammans med [Alloy](http://alloy.liferay.com/ )) och [jQuery](http://jquery.com/ ). De är i stora drag likvärdiga funktionellt, så vilket som bör användas beror på applikationsområdet och hur utvecklingsgruppen är sammansatt. Därför gäller följande tumregel:

jQuery (samt [jQuery UI](http://jqueryui.com/ ) och [jQuery Mobile](http://jquerymobile.com/ ) där behovet finns) är förstahandsval för publika webbtjänster som inte är byggda på Liferay. YUI (samt Alloy) bör användas för tjänster som bygger på Liferay (där YUI + Alloy redan används) och kan användas där det av andra anledningar faller sig naturligt. Däremot ska man så långt det är möjligt undvika att använda båda ramverken i samma projekt.

En stor anledning till att jQuery är förstahandsval för publika webbtjänster som inte är byggda på Liferay är att det finns betydligt fler gränssnitts- och webbutvecklare som är väl insatta i hur man använder det än YUI.

### Versioner 

Om inga beroenden till specifika versioner finns bör man utgå från den senaste versionen av respektive ramverk vid nyutveckling.

###Plugins
Till både YUI och jQuery, men kanske särskilt till jQuery, finns många plugins som ger utökad funktionalitet. Det är naturligtvis bra att det finns färdig kod som man kan använda, men tyvärr håller många tredjepartsplugins en låg kvalitetsnivå, framförallt när det gäller tillgänglighet. Därför måste man innan man använder en plugin undersöka att den uppfyller följande grundläggande krav:

  * Funktionaliteten ska vara användbar och begriplig även för personer som inte använder mus
  * Det ska finnas alternativ för webbläsare som har JavaScript inaktiverat
  * Pluginen ska vara _unobtrusive_, alltså inte kräva tillägg i HTML-koden som orsakar problem eller förvirring när JavaScript saknas
  * Funktionaliteten ska vara skärmläsarvänlig

##Allmänna riktlinjer
Här följer ett antal allmänna riktlinjer som dels underlättar underhåll, dels gör det enklare att uppnå ett fullgott resultat.

###Kommentarer
Använd gärna JSDoc-syntax för att kommentera !JavaScript. JSDoc är ett verktyg som använder kommentarer i !JavaScript för att generera en HTML-fil med dokumentation av scriptet. Mer information om JSDoc finns på [jsdoc-toolkit - A documentation generator for JavaScript](https://github.com/Vastra-Gotalandsregionen//jsdoc-toolkit/ ).
 
Här är ett exempel på hur JSDoc-syntax ser ut:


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
    

Förutom att det underlättar skapandet av dokumentation uppmuntrar JSDoc även till kommentering av funktioner, vilket underlättar vid framtida underhåll och överlämning till andra utvecklare.

###Skrivregler
Precis som för övrig kod underlättar det samarbete och underhåll om alla använder samma skrivregler. En uppsättning konventioner som man kan utgå ifrån är de som finns i dokumentet [Code Conventions for the JavaScript Programming Language](http://javascript.crockford.com/code.html ).

###Gör ingen interaktion beroende av mus
Ett mycket vanligt misstag vid implementering av !JavaScriptlösningar är att skapa interaktivitet som kräver mus. Användare som endast använder tangentbordet för att navigera flyttar oftast inte muspekaren, utan flyttar i stället tangentbordsfokus genom att tabba sig fram eller med hjälp av andra kortkommandon. Det innebär att de endast kan interagera med element som kan få tangentbordsfokus, det vill säga länkar och formulärkontroller.

Att göra funktionalitet beroende av mus, till exempel drag-and-drop utan tangentbordsalternativ, innebär därför stora tillgänglighetsproblem och får ej förekomma.

###Gör inga antaganden om HTML-kod
Skriv inte program som förutsätter att ett visst HTML-element finns i dokumentet. Kontrollera först att det verkligen finns. Anta att ett script ska lägga på eventhanterare på två länkar med olika id:n. Då kan man anta att elementen finns och skriva så här:


    var linkA = document.getElementById('linkA');
    var linkB = document.getElementById('linkB');
    linkA.onclick = alert('linkA');
    linkB.onclick = alert('linkB');
    

Problemet med det är att om antingen `addLang` eller `removeLang` inte finns kommer det att ge ett fel vid körningen. Ett bättre sätt är att först kontrollera att elementen faktiskt finns i det aktuella dokumentet:


    var linkA = document.getElementById('linkA');
    var linkB = document.getElementById('linkB');
    if (!linkA || !linkB) { return; }
    linkA.onclick = alert('linkA');
    linkB.onclick = alert('linkB');
    

Om något av elementen inte finns i dokumentet avbryts scriptet innan det försöker anropa elementen, och inget fel uppstår.

I många fall är det att föredra att låta skriptet själv skapa en del av den HTML-struktur det behöver.

### Lägg all kod i externa filer 
Så långt som möjligt bör man sträva efter att lägga JavaScriptkod i externa filer för att göra den cachebar. I vissa fall kan man dock behöva lägga vissa initieringsanrop direkt i `script`-element.

## Syntaxverifiering och testning 
Att validera !JavaScript är inte lika rakt på sak som att validera HTML eller CSS, men det finns verktyg för syntaxverifiering som är utmärkta hjälpmedel för att hitta felaktigheter och potentiella källor till buggar.

Utöver att verifiera att man har använt korrekt syntax behöver man också genomföra funktionstester i webbläsare.

### Syntaxverifiering 
För att verifiera !JavaScriptsyntax kan man använda "lint checkers" som rapporterar kodsekvenser som kan misstänkas skapa problem och kontrollerar att man följer syntaxregler. Det finns olika sådana, och en del utvecklingsverktyg har den typen av funktionalitet inbyggd eller tillgänglig som tillägg. Det är svårt att rekommendera en specifik lint checker före någon annan – det viktigaste är att man använder något sådant verktyg när man utvecklar.

Om man inte har möjlighet att verifiera JavaScript direkt i sin texteditor eller IDE kan man använda webbaserade verktyg. Här är två exempel:

  * [JSLint](http://www.jslint.com/ ) består av ett textinmatningsfält som man klistrar in koden som ska verifieras i. Se [JSLint Options](http://www.jslint.com/lint.html#options ) för vilka inställningar man kan göra för att styra hur hård kontrollen som görs är.
  * [JavaScript Lint](http://www.javascriptlint.com/ ) har även det ett textinmatningsfält där man klistrar in sin kod, men verktyget finns även som ett fristående program.

###Webbläsarbaserade verktyg
När man felsöker JavaScript i webbläsaren finns det verktyg som kan underlätta mycket. De flesta webbläsare har numera mycket bra verktyg inbyggda – i senare versioner har Internet Explorer, Chrome, Safari och Opera det.

####Firebug (Firefox)
[Firefox](http://www.mozilla.com/firefox/ ) har inget inbyggt utvecklarverktyg, men i stället finns tillägget [Firebug](http://www.getfirebug.com/ ), som bland annat innehåller en !JavaScript-debugger och visar eventuella !JavaScriptfel i en konsoll.

###Funktionstest i webbläsare
Att inga problem rapporteras när man verifierar sin !JavaScriptsyntax och att inga fel visas i webbläsarens felkonsoll innebär inte nödvändigtvis att skriptet kommer att fungera som det är tänkt. Därför är funktionstest i de webbläsare som är aktuella enligt dokumentet [Krav på webbläsare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ) ett viktigt komplement.

###Tolkning av resultaten
Verktygen för syntaxverifiering kan beroende på inställningar vara mycket strikta i sin syntaxtolkning, vilket medför att de rapporterar viss tillåten syntax som problem. Det finns anledningar till att de gör det, så målet bör vara att åtgärda alla rapporterade problem. Verktygen tillhandahåller också dokumentation som förklarar varför de anser syntaxen vara ett problem eller ett potentiellt problem.

Vid funktionstest i webbläsare skall full funktionalitet erhållas i de webbläsare som anges i dokumentet [Krav på webbläsare](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Krav_pa_webblasare ). Inga körningsfel ska heller visas i !JavaScriptkonsollen i de testade webbläsarna.

###Åtgärdande av fel
Om något av verktygen rapporterar att !JavaScriptkoden innehåller fel eller potentiella fel, eller om exekveringsfel uppstår i någon av de aktuella webbläsarna, skall det åtgärdas. Eftersom fel kan ge upphov till följdfel är det lämpligt att börja med att åtgärda det första felet för att därefter testa igen. Proceduren upprepas tills inga fel återstår.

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
