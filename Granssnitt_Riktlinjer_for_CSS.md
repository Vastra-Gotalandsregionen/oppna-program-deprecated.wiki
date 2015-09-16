



#Riktlinjer för CSS

##Innehåll


*Riktlinjer för CSS
 *Innehåll
 *Sammanfattning
 *Inledning
 * CSS-versioner 
  * CSS 2.1 
  * CSS 3 
 *Skrivregler
  * Selektorer 
  * Använd shorthand 
  * Egenskapsordning inom CSS-regler 
 *Undvik CSS-hack
 * Lägg all kod i externa filer 
 *Inlänkning av CSS-filer
*"stylesheet" href
*"text/css" media
*"stylesheet" href
*"text/css" media
*"screen"` på `style`-elementet kommer filerna som laddas med `@import` att endast användas för visning på skärm, och inte vid utskrift. Omvänt kommer filen som laddas med `link`-elementet att enbart användas vid utskrift eftersom `link`-elementet innehåller `media
 *Validering
  *W3C:s tjänst för validering av stilmallskod
  *Tillägg till webbläsare
   *Web Developer Extension (Firefox)
   *Internet Explorer Developer Toolbar
  *Tolkning av resultaten
  *Åtgärdande av fel
 *Referenser

##Sammanfattning
_Detta dokument innehåller riktlinjer för hur man skriver och kvalitetssäkrar CSS-kod som ska användas i Öppna program-lösningar._

_Dokumentets målgrupp är dels gränssnitts- och systemutvecklare som ska leverera webblösningar, dels beställare som vill kvalitetskontrollera leveranser. Goda kunskaper om gränssnittsprogrammering förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod som används för webblösningar är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed.

Förutom att använda korrekt syntax finns andra hänsyn att ta för att den CSS man skriver ska vara lätt att underhålla. I detta dokument finns därför, utöver riktlinjer för validering av CSS och rekommendationer om aktuella CSS-versioner, förslag på skrivregler för CSS och rekommendationer för hur man länkar in CSS-filer.

## CSS-versioner 
För att styra presentationen av webblösningar ska [CSS 2.1](http://www.w3.org/TR/CSS21/ ) plus vid behov de delar av CSS 3 som har implementerats av webbläsare i tillräckligt hög grad användas. Vad "i tillräckligt hög grad" innebär beror på hur viktigt det är att den visuella presentationen blir lika bra i äldre webbläsare som i moderna sådana.

Observera att det mycket väl går att använda CSS som inte stöds av alla aktuella webbläsare så länge det inte medför att innehåll eller funktionalitet blir lidande i de webbläsare som har ofullständigt stöd.

### CSS 2.1 

[CSS 2.1](http://www.w3.org/TR/CSS21/ ) är en stabil specifikation (dess status är "Recommendation") och det mesta i den stöds av alla nyare webbläsare (för Internet Explorer från version 8 och framåt).

### CSS 3 
Utöver CSS 2.1 har de flesta webbläsare stöd för delar av CSS 3. Detta stöd förbättras snabbt i takt med att nya versioner av webbläsare släpps. Egenskaper som definieras av CSS 3 kan därmed användas så länge det inte medför försämrad användbarhet eller tillgänglighet i de webbläsare som ännu inte har implementerat dem.

CSS 3 är inte en homogen specifikation utan består av ett (ganska stort) antal olika moduler som är olika mogna och olika väl implementerade. Exempel på moduler som i dagsläget har brett webbläsarstöd är:

  * [Selectors Level 3](http://www.w3.org/TR/css3-selectors/ )
  * [CSS Color Module Level 3](http://www.w3.org/TR/css3-color/ )
  * [CSS Backgrounds and Borders Module Level 3](http://www.w3.org/TR/css3-background/ )
  * [Media Queries](http://www.w3.org/TR/css3-mediaqueries/ )
  * [CSS Text Level 3](http://www.w3.org/TR/css3-text/ )

När man använder CSS 3 måste man i de flesta fall använda [vendor-prefix](http://www.w3.org/TR/CSS21/syndata.html#vendor-keywords ), det vill säga webbläsarspecifika syntaxtillägg, för att kunna applicera egenskaper som inte är fullt standardiserade ännu. Så länge man är medveten om att det finns en risk att specifikationen ändras utgör inte detta något hinder för att använda egenskaper definierade i CSS 3.

En viktig sak att tänka på när man använder vendor-prefix är att även inkludera den standardiserade syntaxen och lägga den sist. Här är ett exempel på hur det kan se ut när man skapar rundade hörn med egenskapen `border-radius`:


    .module {
        -moz-border-radius:4px;
        -webkit-border-radius:4px;
        border-radius:4px;
    }
    

##Skrivregler
För att underlätta samarbete mellan olika utvecklare såväl som framtida underhåll är det bra om man alltid använder samma format när man skriver CSS-regler. Här följer några sådana skrivregler.

### Selektorer 

CSS-regler med flera egenskaper – en egenskap per rad:


    h1 {
        margin-bottom:1em;
        font-size:2em;
    }
    

Regler med en egenskap – en enda rad:


    h1 {font-size:2em;}
    

Regler med multipla selektorer – varje selektor på egen rad:


    h1,
    h2,
    h3 {
        margin-bottom:0;
        font-family:Arial, Helvetica, sans-serif;
    }
    

Gemensamt för dessa är att egenskaper skrivs utan mellanslag mellan kolon och egenskapens värde.

### Använd shorthand 
I CSS finns många sätt att skriva regler i kortare format, _shorthand_, för att på så sätt göra koden mer kompakt och överskådlig. Anta att ett element ska ha olika marginal åt alla fyra håll. Då kan man skriva på följande sätt:


    1. my-element {
        margin-top:1em;
        margin-right:2em;
        margin-bottom:3em;
        margin-left:4em;
    }
    

Det fungerar och är inte felaktigt. Det är däremot ineffektivt och leder i längden till onödigt stora och svåröverskådliga CSS-filer. Ett mer kompakt sätt att ange marginalerna på är detta:


    1. my-element {margin:1em 2em 3em 4em;}
    

I detta sätt att skriva anges värdena i ordningen top, right, bottom, left.

Samma metod kan användas för egenskaperna `padding` och `border`.

På liknande sätt kan även egenskaper som berör text skrivas ihop. Följande regel:


    h1 {
        font-weight:bold;
        font-size:1.7em;
        line-height:1.0;
        font-family:Arial, Helvetica, sans-serif;
    }
    

Kan i stället skrivas så här:


    h1 {font:bold 1.7em/1.0 Arial, Helvetica, sans-serif;}
    

Det finns som tidigare fler sätt att skriva shorthand-CSS. För en fullständig beskrivning av dessa, se W3C:s [CSS 2.1-specifikation](http://www.w3.org/TR/CSS21/ ).

### Egenskapsordning inom CSS-regler 
För att underlätta samarbete mellan olika utvecklare såväl som framtida underhåll är det bra om man alltid skriver enskilda egenskaper i CSS-regler i samma ordning. Ordningen har i de flesta fall ingen praktisk betydelse för slutresultatet i webbläsaren, men om man som utvecklare vet att ordningen alltid är densamma går det snabbare att sätta sig in i och göra ändringar i andra utvecklares kod.

Följande ordning bör användas som tumregel:


    display
    position
    top
    right
    bottom
    left
    z-index
    float
    clear
    box-sizing
    width
    height
    overflow
    margin
    padding
    list-style
    border
    border-width
    border-style
    border-color
    border-radius
    box-shadow
    color
    background
    background-color
    background-image
    background-repeat
    background-position
    opacity
    font
    font-weight
    font-size
    line-height
    font-family
    text-decoration
    text-shadow
    text-align
    white-space
    

Ordningen baseras på hur mycket strukturell påverkan en egenskap har. Först kommer `display`, som avgör om elementet över huvud taget ritas upp och på slutet kommer egenskaper som påverkar hur elementets textinnehåll ser ut.

När nya egenskaper tillkommer bör de placeras där de strukturellt passar in bäst.

Det finns andra varianter av denna ordning. En del föredrar att lägga egenskaperna i alfabetisk ordning. Haken med det är att en del egenskaper som hör tätt ihop kan komma att ligga långt ifrån varandra (`width` och `height` samt `right` och `bottom` är exempel).

##Undvik CSS-hack
I de fall där skillnader i implementering mellan webbläsare gör det nödvändigt att förse olika webbläsare med olika CSS för att uppnå samma resultat är det önskvärt att undvika så kallade [CSS-hack](http://css-discuss.incutio.com/?page=CssHack ).

CSS-hack innebär att man utnyttjar webbläsarbuggar och skillnader i CSS-implementationer för att gömma enskilda CSS-regler från vissa webbläsare eller att ge webbläsare med bristande CSS-stöd anpassade regler. Eftersom CSS-hack i de flesta fall bygger på inofficiella buggar anses de av många vara osäkra att använda. Best practice är att undvika dem så långt det är möjligt.

I praktiken är det endast Internet Explorer som behöver få anpassad CSS, eftersom övriga webbläsare som är aktuella har mycket gott stöd för CSS. För Internet Explorer för Windows finns Conditional Comments som ett säkrare alternativ till CSS-hack. Conditional Comments beskrivs närmare i avsnittet "Inlänkning av CSS-filer".

I den IE-specifika CSS-filen, som i allmänhet bör laddas endast i IE 8 och äldre, kan dock CSS-hack användas för att skilja olika versioner av IE åt. Det finns tre beprövade hack som man kan använda för att påverka endast IE 6, både IE 6 och IE 7, eller IE 7 och nyare:

  * [Star html-hacket](http://en.wikipedia.org/wiki/CSS_filter#Star_HTML_hack ) fungerar endast i IE 6 och tidigare
  * [Star-hacket](http://en.wikipedia.org/wiki/CSS_filter#Star_hack ) fungerar endast i IE 7 och tidigare
  * [Child selector-hacket](http://en.wikipedia.org/wiki/CSS_filter#Child_selector_hack ) fungerar endast i IE 7 och senare

Några exempel:


    /* Påverkar endast IE 6 och tidigare */
    * html {color:#000;}
    
    /* Påverkar både IE 6 och IE 7 */
    * html {*color:#000;}
    
    /* Påverkar IE 7 och senare */
    html > body {color:#000;}
    

Genom att kombinera dessa hack i en fil som enbart laddas i Internet Explorer kan man träffa rätt med eventuella anpassningar för olika versioner.

## Lägg all kod i externa filer 
Undvik att ange CSS med hjälp av `style`-attribut. Det försvårar underhåll, saknar stöd för media-specifik CSS och gör att webbläsare inte kan cacha CSS-koden. All CSS bör i första hand specificeras i externa filer och endast i undantagsfall i `style`-element i `head`-elementet eller i sista hand i `style`-attribut.

##Inlänkning av CSS-filer
När man länkar in CSS-filer bör man göra det på ett sätt som gör att äldre webbläsare (som har obefintligt eller dåligt stöd för CSS) inte applicerar de regler de innehåller. Man bör också ange vilket eller vilka medier respektive CSS-fil är avsedd för.

Om behovet finns, vilket det ofta gör, kan man också ladda en fil som innehåller fixar för äldre versioner Internet Explorer för Windows, som har betydligt buggigare och sämre stöd för CSS än övriga webbläsare. Detta gäller särskilt IE 7 och äldre. I IE 8 är stödet för CSS 2.1 jämförbart med modernare webbläsare, men även den versionen saknar stöd för CSS 3.

Här är ett exempel på hur CSS-filer kan laddas in för att gömma dem från en del äldre webbläsare samt hur man skickar en IE-specifik CSS-fil till enbart Internet Explorer 8 och äldre:


    <style media="screen">
        @import '/css/main.css';
    </style>
    <!-- [ 9 ]  ( 9 ) (IE)(lt)(if)>
    <link rel#"stylesheet" href"/css/ie.css" type#"text/css" media"screen" />
    <! [ endif ]  ( endif ) -->
    <link rel#"stylesheet" href"/css/print.css" type#"text/css" media"print" />
    

Med "äldre webbläsare" avses här i första hand Netscape 4 och äldre, Internet Explorer för Mac samt Internet Explorer 4 och äldre för Windows. De laddar i detta fall inte in CSS-filen som anges med `@import`.

`media`-attributet används för att styra vilket eller vilka media de olika CSS-filerna används till. Genom att ange `media#"screen"` på `style`-elementet kommer filerna som laddas med `@import` att endast användas för visning på skärm, och inte vid utskrift. Omvänt kommer filen som laddas med `link`-elementet att enbart användas vid utskrift eftersom `link`-elementet innehåller `media"print"`. Det gör att man enkelt kan göra så att till exempel layout, typsnitt och textstorlek automatisk anpassas för utskrift när användaren skriver ut ett dokument från sin webbläsare, utan att utvecklaren behöver skapa en särskild sida för utskrift.

Avsnittet som laddar in en CSS-fil enbart för Internet Explorer för Windows använder en teknik som Microsoft kallar för [Conditional Comments](http://msdn2.microsoft.com/en-us/library/ms537512(VS.85).aspx ). Den stöds av Internet Explorer 5-9 (kommer inte att stödjas av IE10). Övriga webbläsare behandlar denna typ av kommentar som en vanlig HTML-kommentar, bortser från innehållet och laddar följaktligen inte in CSS-filen som anges där.

##Validering
Ta för vana att validera all CSS regelbundet, och särskilt före leverans. Även om fel i CSS i många fall inte är lika kritiska som felaktigheter i HTML kan man ofta hitta svaret till konstigheter eller webbläsarskillnader i presentationen i felaktig CSS. Det kan vara så enkelt som ett glömt semikolon i en regel.

###W3C:s tjänst för validering av stilmallskod
CSS valideras med hjälp av W3C:s tjänst för validering av stilmallskod (hädanefter kallad CSS-valideraren), en gratistjänst som finns på http://jigsaw.w3.org/css-validator/.

I CSS-validerarens webbaserade gränssnitt kan man ange den kod som ska valideras genom att:

  * ange en URL
  * ladda upp en fil
  * klistra in kod i ett textfält

Avancerade inställningar kan göras vid behov. Observera att CSS-valideraren i nuläget är förinställd på att validera mot CSS 2.1-specifikationen. Om stilmallarna använder selektorer eller egenskaper som definieras i en senare version av CSS måste man manuellt ange vilken version valideraren ska använda. Val för detta finns i validerarens utökade gränssnitt.

Var medveten om att CSS-egenskaper som använder så kallade [vendor-prefix](http://www.w3.org/TR/CSS21/syndata.html#vendor-keywords ) (till exempel `-moz-`, `-webkit-` och `-o-`) normalt ger valideringsfel, vilket kan göra att man får mängder med fel som visserligen syntaxmässigt är fel men ändå är avsiktliga. Det kan göra det svårt att se fel som man verkligen vill hitta. Genom att i CSS-validerarens utökade gränssnitt ändra inställningen för "Vendor Extensions" till "Warnings" ger de i stället varningar, vilket minskar risken att man missar "riktiga" syntaxfel.

###Tillägg till webbläsare
För att underlätta valideringsarbetet kan man använda diverse tillägg till webbläsare för att slippa mata in stilmallens kod eller URL manuellt.

####Web Developer Extension (Firefox)
För [Firefox](http://www.mozilla.com/firefox/ ) finns tillägget [Web Developer Extension](http://chrispederick.com/work/webdeveloper/ ) som har funktioner för att automatiskt ladda upp kod till CSS-valideraren. För att validera ett dokument laddar man det i webbläsaren och väljer "Tools/Validate CSS". Detta förutsätter att dokumentet finns publikt åtkomligt, det vill säga att det inte är skyddat av till exempel inloggning.

För att validera dokument som inte är publikt åtkomliga kan man i stället välja "Tools/Validate Local CSS", varvid koden, inte sidans URL, skickas till CSS-valideraren.

Notera att detta validerar mot CSS 2.1 om man inte ändrar inställningarna i Web Developer Extension.

####Internet Explorer Developer Toolbar
I Internet Explorer 8 och senare finns ett inbyggt utvecklingsverktyg som precis som Web Developer Extension automatiskt laddar upp den aktuella sidans kod till CSS-valideraren.

###Tolkning av resultaten
Om det finns fel i koden som valideras listas de på resultatsidan som skapas av CSS-valideraren. För varje fel visas vilken rad det finns på samt möjliga orsaker till felet.

Helst vill man slippa valideringsfel i sin CSS-kod. Det kan dock vara svårt att nå dit när man använder CSS 3 eftersom CSS-valideraren inte har stöd för alla CSS 3-moduler. Valideringsfel orsakade av egenskaper som beskrivs i de olika CSS 3-modulerna får man därför acceptera. I dessa fall är det upp till utvecklaren att manuellt kontrollera att man har använt korrekt syntax.

Andra undantag gäller när valideringsfelen är isolerade till en webbläsarspecifik CSS-fil för Internet Explorer. I vissa fall behöver man använda felaktig, webbläsarspecifik CSS för att komma tillrätta med ofullkomligheter i Internet Explorer, främst i version 7 och äldre. Se avsnittet "Inlänkning av CSS-filer" för mer information om hur man gör för att en CSS-fil enbart ska läsas in av Internet Explorer.

En CSS-validering genererar ofta ett flertal varningar om att endast förgrunds- eller bakgrundsfärg är specificerat i en deklaration. Detta är endast varningar som är till för att göra utvecklaren uppmärksam på att det kan orsaka problem i kombination med användarens inställningar. I praktiken innebär det dock sällan något problem.

Mer utförlig information om denna typ av varning finns i artikeln [CSS Validator colour warnings are not errors](http://www.456bereastreet.com/archive/200610/css_validator_colour_warnings_are_not_errors/ ).

###Åtgärdande av fel
Valideringsfel som är faktiska och oavsiktliga fel ska korrigeras. Fel som inte kan åtgärdas och inte beror på användning av CSS 3-moduler som CSS-valideraren saknar stöd för ska dokumenteras.

##Referenser
  1.  CSS 2.1: http://www.w3.org/TR/CSS21/
  1.  Vendor-prefix: http://www.w3.org/TR/CSS21/syndata.html#vendor-keywords
  1.  CSS 3: http://www.w3.org/Style/CSS/current-work#CSS3
  1.  W3C CSS Validation Service: http://jigsaw.w3.org/css-validator/
  1.  Firefox: http://www.mozilla.com/firefox/
  1.  Web Developer Extension: http://chrispederick.com/work/webdeveloper/
  1.  CSS Validator colour warnings are not errors: http://www.456bereastreet.com/archive/200610/css_validator_colour_warnings_are_not_errors/
  1.  About Conditional Comments: http://msdn2.microsoft.com/en-us/library/ms537512(VS.85).aspx
  1.  Star html-hacket: http://en.wikipedia.org/wiki/CSS_filter#Star_HTML_hack
  1.  Star-hacket: http://en.wikipedia.org/wiki/CSS_filter#Star_hack
  1.  Child selector-hacket: http://en.wikipedia.org/wiki/CSS_filter#Child_selector_hack
