



#Riktlinjer för HTML

##Innehåll


*Riktlinjer för HTML
 *Innehåll
 *Sammanfattning
 *Inledning
 * HTML-versioner 
 *Allmänna riktlinjer
  *Ange dokumentets språk
  *Överspecificera inte
*"#" class
*"#" class
*"#" class
   *Använd enhetlig namngivning för klasser och id
  *Undvik inline-CSS
  *Undvik event handlers i HTML-kod
 *Validering
  *W3C:s tjänst för validering av uppmärkningskod
  *Tillägg till webbläsare
   *Web Developer Extension (Firefox)
   *HTML Validator Extension (Firefox)
   *Internet Explorer Developer Toolbar
  *Tolkning av resultaten
  *Åtgärdande av fel
 *Referenser

##Sammanfattning
_Detta dokument innehåller riktlinjer för hur man skriver och kvalitetssäkrar HTML-kod som ska användas i Öppna program-lösningar. Med HTML avses här både HTML 4.01, HTML5 och XHTML._

_Dokumentets målgrupp är dels gränssnitts- och systemutvecklare som ska leverera webblösningar, dels beställare som vill kvalitetskontrollera leveranser. Goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed.

Men att skriva bra HTML-kod handlar om mer än att se till att den validerar. Det finns en mängd andra saker man behöver ta hänsyn till för att slutresultatet ska bli tillgängligt, interoperabelt och enkelt att underhålla. Här beskrivs en del av de mest grundläggande sakerna man bör tänka på.

## HTML-versioner 
För uppmärkning av webbdokument finns flera olika varianter av HTML och XHTML som kan användas. Tidigare har [XHTML 1.0 Strict](http://www.w3.org/TR/xhtml1/ ) rekommenderats som förstahandsval. Nu (i slutet av 2011) har dock [HTML5](http://www.w3.org/TR/html5/ ) blivit såpass stabilt och webbläsarstödet blivit så bra att så länge det inte finns några speciella skäl att välja HTML 4.01 eller XHTML 1.0 bör nystartade projekt använda sig av HTML5.

HTML5 har mindre strikta syntaxkrav än XHTML, men för att underlätta samarbete mellan utvecklare och göra HTML-kod enklare att läsa bör XHTML-lik syntax användas.

Det vill säga:

  * Skriv alla tagg- och attributnamn med gemener
  * Omge alla attributvärden med citationstecken
  * Avsluta alla icke-tomma element explicit (HTML5 tillåter att man utelämnar vissa avslutande taggar, som `</p>` och `</li>`, men det försämrar kodens läsbarhet och är inte kompatibelt med XHTML)
  * Avsluta tomma element explicit (`<br />` i stället för `<br>`)

När man använder HTML5 måste man också göra det på ett sätt som inte ställer till med problem i äldre webbläsare. Dit hör i första hand Internet Explorer 8 och tidigare, som inte kan applicera CSS på de nya elementen i HTML5. Som vid all gränssnittutveckling gäller det att ha [Progressive Enhancement](http://en.wikipedia.org/wiki/Progressive_enhancement ) som en ledstjärna och hela tiden vara medveten om hur äldre webbläsare hanterar nya element och attribut.

##Allmänna riktlinjer
Här följer ett antal allmänna riktlinjer för HTML som dels underlättar underhåll, dels gör det enklare att uppnå ett fullgott resultat.

###Ange dokumentets språk
För att program, främst talsynteser och sökmotorer, ska kunna vara säkra på vilket talat språk dokumentets innehåll är på ska detta anges med hjälp av attributet `lang` på den öppnande `html`-taggen. För ett dokument vars innehåll är på svenska ser det ut så här:


    <html lang="sv">
    

Språket anges med en kod enligt rekommendationerna i W3C:s dokument [Language tags in HTML and XML](http://www.w3.org/International/articles/language-tags/ ).

###Överspecificera inte
Ett vanligt misstag är att använda onödigt många klasser i HTML-koden. När till exempel en lista ska märkas upp är det nästan aldrig nödvändigt att ge varje listelement ett `class`-attribut. Både CSS och !JavaScript kan komma åt de enskilda listelementen ändå genom att utgå från själva listelementet.

Undvik att skriva så här:


    <ul class="news-list">
        <li class="news-list-item">
            <a href#"#" class"news-list-link"></a>
        </li>
        <li class="news-list-item">
            <a href#"#" class"news-list-link"></a>
        </li>
        <li class="news-list-item">
            <a href#"#" class"news-list-link"></a>
        </li>
    </ul>
    

Det är nästan alltid fullt tillräckligt, och därmed bättre, att skriva så här:


    <ul class="news-list">
        <li>
            <a href="#"></a>
        </li>
        <li>
            <a href="#"></a>
        </li>
        <li>
            <a href="#"></a>
        </li>
    </ul>
    

Motsvarande CSS skulle i det första fallet kunna se ut så här:


    .news-list .news-list-item .news-list-link { }
    

Men detta är fullt tillräckligt och mycket enklare att läsa:


    .news-list a { }
    

####Använd enhetlig namngivning för klasser och id
Ytterligare en stilfråga som underlättar samarbetet mellan olika utvecklare är att använda samma skrivregler för id och klassnamn. En tumregel är att använda enbart gemener och separera klasser eller id som består av flera ord med bindestreck. Exempel:


    <div id="login-status"> </div>
    
    <div class="search-module"> </div>
    

###Undvik inline-CSS
Undvik att ange CSS med hjälp av `style`-attribut. Det försvårar underhåll, saknar stöd för media-specifik CSS och gör att webbläsare inte kan cacha CSS-koden. All CSS bör i första hand specificeras i externa filer och endast i undantagsfall i `style`-element i `head`-elementet eller i sista hand i `style`-attribut.

###Undvik event handlers i HTML-kod
Skriv inga event handlers som `onload` eller `onclick` för !JavaScript direkt i HTML-koden. Använd alltid externt laddad !JavaScript och applicera event handlers med hjälp av det JavaScriptramverk som används i projektet (normalt YUI eller jQuery).

##Validering
Ta för vana att validera all HTML regelbundet, och särskilt före leverans. Validering är en utmärkt hjälp för att kontrollera att inga misstag har slunkit in i koden, och korrekt skriven HTML är en grundförutsättning för interoperabilitet, tillgänglighet och framtidssäkring.

Det finns flera olika kostnadsfria verktyg som hjälper till med validering av HTML.

###W3C:s tjänst för validering av uppmärkningskod
HTML valideras säkrast med hjälp av W3C:s tjänst för validering av uppmärkningskod (hädanefter kallad HTML-valideraren), en gratistjänst som finns på http://validator.w3.org/.

I HTML-validerarens webbaserade gränssnitt kan man ange vilken kod som ska valideras genom att:

  * ange en URL
  * ladda upp en fil
  * klistra in sidans kod i ett textfält

Avancerade inställningar kan göras vid behov.

###Tillägg till webbläsare
För att underlätta valideringsarbetet kan man använda diverse tillägg till webbläsare för att slippa mata in sidans URL manuellt. Vissa webbläsare har sådana verktyg inbyggda.

####Web Developer Extension (Firefox)
För [Firefox](http://www.mozilla.com/firefox/ ) finns tillägget [Web Developer Extension](http://chrispederick.com/work/webdeveloper/ ) som har funktioner för att automatiskt ladda upp kod till HTML-valideraren. För att validera ett dokument laddar man det i webbläsaren och väljer "Tools/Validate HTML". Detta förutsätter att dokumentet finns publikt åtkomligt, det vill säga att det inte är skyddat av till exempel inloggning.

För att validera dokument som inte är publikt åtkomliga kan man i stället välja "Tools/Validate Local HTML", varvid koden, inte sidans URL, skickas till HTML-valideraren.

####HTML Validator Extension (Firefox)
Ett annat tillägg för Firefox är [HTML Validator Extension](http://users.skynet.be/mgueury/mozilla/ ). Tillägget kan ställas in så att det använder samma algoritm som W3C:s HTML-validerare, vilket gör det mycket pålitligt. Det kompletterar dessutom kodvalideringen med Tidy, ett verktyg som förutom kodsyntax kan varna för möjliga tillgänglighetsproblem.

Den rekommenderade inställningen för HTML Validator Extension är "Serial", vilket innebär att koden först kontrolleras med SGML-algoritmen (den som HTML-valideraren använder) och sedan med Tidy. Denna kombination hjälper till att hitta många fel och potentiella orsaker till kompatibilitetsproblem.

HTML Validator Extension validerar automatiskt alla sidor man öppnar i webbläsaren, och den gör det lokalt utan att skicka någon kod till en annan server. Det gör verktyget mycket lämpligt för miljöer som är inloggningsskyddade eller under utveckling, och att det alltid är aktivt gör att det är mycket enkelt att kontrollera att man använder korrekt HTML-syntax.

Notera dock att HTML Validator Extension tyvärr inte har inbyggt stöd för HTML5. Det innebär att tillägget inte kan validera HTML5 utan att skicka koden till W3C:s valideringstjänst.

####Internet Explorer Developer Toolbar
I Internet Explorer 8 och senare finns ett inbyggt utvecklingsverktyg som precis som Web Developer Extension automatiskt laddar upp den aktuella sidans kod till W3C:s valideringstjänst.

###Tolkning av resultaten
För godkänt resultat krävs att inga valideringsfel rapporteras. Undantag kan göras om felen beror på element eller attribut som är avsedda att förbättra webblösningens tillgänglighet. Ett exempel på det är de fel som genereras av `role`-attribut och andra [WAI-ARIA](http://www.w3.org/TR/wai-aria/ )-relaterade attribut om man använder dem med HTML 4.01 eller XHTML 1.0.

Om fel upptäcks, se avsnittet "Åtgärdande av fel". Även varningar bör åtgärdas (förutom varningar om att man använder HTML5-validering).

###Åtgärdande av fel
Om HTML-valideraren hittar problem i koden som valideras listas de på resultatsidan som fel och/eller varningar. För varje fel visas vilken rad det finns på samt möjliga orsaker till felet. Eftersom vissa typer av fel leder till flera följdfel är det mest effektiva tillvägagångssättet vid åtgärdande av valideringsfel att börja med det första rapporterade felet och därefter validera igen.

##Referenser
  1.  XHTML 1.0 Strict: http://www.w3.org/TR/xhtml1/
  1.  HTML5: http://www.w3.org/TR/html5/
  1.  Progressive Enhancement http://en.wikipedia.org/wiki/Progressive_enhancement
  1.  W3C Markup Validation Service: http://validator.w3.org/
  1.  Firefox: http://www.mozilla.com/firefox/
  1.  Web Developer Extension: http://chrispederick.com/work/webdeveloper/
  1.  HTML Validator Extension: http://users.skynet.be/mgueury/mozilla/
  1.  Tidy: http://tidy.sourceforge.net/
  1.  WAI-ARIA: http://www.w3.org/TR/wai-aria/
