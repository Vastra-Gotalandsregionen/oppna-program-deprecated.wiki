



#Riktlinjer f�r CSS

##Inneh�ll


*Riktlinjer f�r CSS
 *Inneh�ll
 *Sammanfattning
 *Inledning
 * CSS-versioner 
  * CSS 2.1 
  * CSS 3 
 *Skrivregler
  * Selektorer 
  * Anv�nd shorthand 
  * Egenskapsordning inom CSS-regler 
 *Undvik CSS-hack
 * L�gg all kod i externa filer 
 *Inl�nkning av CSS-filer
*"stylesheet" href
*"text/css" media
*"stylesheet" href
*"text/css" media
*"screen"` p� `style`-elementet kommer filerna som laddas med `@import` att endast anv�ndas f�r visning p� sk�rm, och inte vid utskrift. Omv�nt kommer filen som laddas med `link`-elementet att enbart anv�ndas vid utskrift eftersom `link`-elementet inneh�ller `media
 *Validering
  *W3C:s tj�nst f�r validering av stilmallskod
  *Till�gg till webbl�sare
   *Web Developer Extension (Firefox)
   *Internet Explorer Developer Toolbar
  *Tolkning av resultaten
  *�tg�rdande av fel
 *Referenser

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r hur man skriver och kvalitetss�krar CSS-kod som ska anv�ndas i �ppna program-l�sningar._

_Dokumentets m�lgrupp �r dels gr�nssnitts- och systemutvecklare som ska leverera webbl�sningar, dels best�llare som vill kvalitetskontrollera leveranser. Goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod som anv�nds f�r webbl�sningar �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed.

F�rutom att anv�nda korrekt syntax finns andra h�nsyn att ta f�r att den CSS man skriver ska vara l�tt att underh�lla. I detta dokument finns d�rf�r, ut�ver riktlinjer f�r validering av CSS och rekommendationer om aktuella CSS-versioner, f�rslag p� skrivregler f�r CSS och rekommendationer f�r hur man l�nkar in CSS-filer.

## CSS-versioner 
F�r att styra presentationen av webbl�sningar ska [CSS 2.1](http://www.w3.org/TR/CSS21/ ) plus vid behov de delar av CSS 3 som har implementerats av webbl�sare i tillr�ckligt h�g grad anv�ndas. Vad "i tillr�ckligt h�g grad" inneb�r beror p� hur viktigt det �r att den visuella presentationen blir lika bra i �ldre webbl�sare som i moderna s�dana.

Observera att det mycket v�l g�r att anv�nda CSS som inte st�ds av alla aktuella webbl�sare s� l�nge det inte medf�r att inneh�ll eller funktionalitet blir lidande i de webbl�sare som har ofullst�ndigt st�d.

### CSS 2.1 

[CSS 2.1](http://www.w3.org/TR/CSS21/ ) �r en stabil specifikation (dess status �r "Recommendation") och det mesta i den st�ds av alla nyare webbl�sare (f�r Internet Explorer fr�n version 8 och fram�t).

### CSS 3 
Ut�ver CSS 2.1 har de flesta webbl�sare st�d f�r delar av CSS 3. Detta st�d f�rb�ttras snabbt i takt med att nya versioner av webbl�sare sl�pps. Egenskaper som definieras av CSS 3 kan d�rmed anv�ndas s� l�nge det inte medf�r f�rs�mrad anv�ndbarhet eller tillg�nglighet i de webbl�sare som �nnu inte har implementerat dem.

CSS 3 �r inte en homogen specifikation utan best�r av ett (ganska stort) antal olika moduler som �r olika mogna och olika v�l implementerade. Exempel p� moduler som i dagsl�get har brett webbl�sarst�d �r:

  * [Selectors Level 3](http://www.w3.org/TR/css3-selectors/ )
  * [CSS Color Module Level 3](http://www.w3.org/TR/css3-color/ )
  * [CSS Backgrounds and Borders Module Level 3](http://www.w3.org/TR/css3-background/ )
  * [Media Queries](http://www.w3.org/TR/css3-mediaqueries/ )
  * [CSS Text Level 3](http://www.w3.org/TR/css3-text/ )

N�r man anv�nder CSS 3 m�ste man i de flesta fall anv�nda [vendor-prefix](http://www.w3.org/TR/CSS21/syndata.html#vendor-keywords ), det vill s�ga webbl�sarspecifika syntaxtill�gg, f�r att kunna applicera egenskaper som inte �r fullt standardiserade �nnu. S� l�nge man �r medveten om att det finns en risk att specifikationen �ndras utg�r inte detta n�got hinder f�r att anv�nda egenskaper definierade i CSS 3.

En viktig sak att t�nka p� n�r man anv�nder vendor-prefix �r att �ven inkludera den standardiserade syntaxen och l�gga den sist. H�r �r ett exempel p� hur det kan se ut n�r man skapar rundade h�rn med egenskapen `border-radius`:


    .module {
        -moz-border-radius:4px;
        -webkit-border-radius:4px;
        border-radius:4px;
    }
    

##Skrivregler
F�r att underl�tta samarbete mellan olika utvecklare s�v�l som framtida underh�ll �r det bra om man alltid anv�nder samma format n�r man skriver CSS-regler. H�r f�ljer n�gra s�dana skrivregler.

### Selektorer 

CSS-regler med flera egenskaper � en egenskap per rad:


    h1 {
        margin-bottom:1em;
        font-size:2em;
    }
    

Regler med en egenskap � en enda rad:


    h1 {font-size:2em;}
    

Regler med multipla selektorer � varje selektor p� egen rad:


    h1,
    h2,
    h3 {
        margin-bottom:0;
        font-family:Arial, Helvetica, sans-serif;
    }
    

Gemensamt f�r dessa �r att egenskaper skrivs utan mellanslag mellan kolon och egenskapens v�rde.

### Anv�nd shorthand 
I CSS finns m�nga s�tt att skriva regler i kortare format, _shorthand_, f�r att p� s� s�tt g�ra koden mer kompakt och �versk�dlig. Anta att ett element ska ha olika marginal �t alla fyra h�ll. D� kan man skriva p� f�ljande s�tt:


    1. my-element {
        margin-top:1em;
        margin-right:2em;
        margin-bottom:3em;
        margin-left:4em;
    }
    

Det fungerar och �r inte felaktigt. Det �r d�remot ineffektivt och leder i l�ngden till on�digt stora och sv�r�versk�dliga CSS-filer. Ett mer kompakt s�tt att ange marginalerna p� �r detta:


    1. my-element {margin:1em 2em 3em 4em;}
    

I detta s�tt att skriva anges v�rdena i ordningen top, right, bottom, left.

Samma metod kan anv�ndas f�r egenskaperna `padding` och `border`.

P� liknande s�tt kan �ven egenskaper som ber�r text skrivas ihop. F�ljande regel:


    h1 {
        font-weight:bold;
        font-size:1.7em;
        line-height:1.0;
        font-family:Arial, Helvetica, sans-serif;
    }
    

Kan i st�llet skrivas s� h�r:


    h1 {font:bold 1.7em/1.0 Arial, Helvetica, sans-serif;}
    

Det finns som tidigare fler s�tt att skriva shorthand-CSS. F�r en fullst�ndig beskrivning av dessa, se W3C:s [CSS 2.1-specifikation](http://www.w3.org/TR/CSS21/ ).

### Egenskapsordning inom CSS-regler 
F�r att underl�tta samarbete mellan olika utvecklare s�v�l som framtida underh�ll �r det bra om man alltid skriver enskilda egenskaper i CSS-regler i samma ordning. Ordningen har i de flesta fall ingen praktisk betydelse f�r slutresultatet i webbl�saren, men om man som utvecklare vet att ordningen alltid �r densamma g�r det snabbare att s�tta sig in i och g�ra �ndringar i andra utvecklares kod.

F�ljande ordning b�r anv�ndas som tumregel:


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
    

Ordningen baseras p� hur mycket strukturell p�verkan en egenskap har. F�rst kommer `display`, som avg�r om elementet �ver huvud taget ritas upp och p� slutet kommer egenskaper som p�verkar hur elementets textinneh�ll ser ut.

N�r nya egenskaper tillkommer b�r de placeras d�r de strukturellt passar in b�st.

Det finns andra varianter av denna ordning. En del f�redrar att l�gga egenskaperna i alfabetisk ordning. Haken med det �r att en del egenskaper som h�r t�tt ihop kan komma att ligga l�ngt ifr�n varandra (`width` och `height` samt `right` och `bottom` �r exempel).

##Undvik CSS-hack
I de fall d�r skillnader i implementering mellan webbl�sare g�r det n�dv�ndigt att f�rse olika webbl�sare med olika CSS f�r att uppn� samma resultat �r det �nskv�rt att undvika s� kallade [CSS-hack](http://css-discuss.incutio.com/?page=CssHack ).

CSS-hack inneb�r att man utnyttjar webbl�sarbuggar och skillnader i CSS-implementationer f�r att g�mma enskilda CSS-regler fr�n vissa webbl�sare eller att ge webbl�sare med bristande CSS-st�d anpassade regler. Eftersom CSS-hack i de flesta fall bygger p� inofficiella buggar anses de av m�nga vara os�kra att anv�nda. Best practice �r att undvika dem s� l�ngt det �r m�jligt.

I praktiken �r det endast Internet Explorer som beh�ver f� anpassad CSS, eftersom �vriga webbl�sare som �r aktuella har mycket gott st�d f�r CSS. F�r Internet Explorer f�r Windows finns Conditional Comments som ett s�krare alternativ till CSS-hack. Conditional Comments beskrivs n�rmare i avsnittet "Inl�nkning av CSS-filer".

I den IE-specifika CSS-filen, som i allm�nhet b�r laddas endast i IE 8 och �ldre, kan dock CSS-hack anv�ndas f�r att skilja olika versioner av IE �t. Det finns tre bepr�vade hack som man kan anv�nda f�r att p�verka endast IE 6, b�de IE 6 och IE 7, eller IE 7 och nyare:

  * [Star html-hacket](http://en.wikipedia.org/wiki/CSS_filter#Star_HTML_hack ) fungerar endast i IE 6 och tidigare
  * [Star-hacket](http://en.wikipedia.org/wiki/CSS_filter#Star_hack ) fungerar endast i IE 7 och tidigare
  * [Child selector-hacket](http://en.wikipedia.org/wiki/CSS_filter#Child_selector_hack ) fungerar endast i IE 7 och senare

N�gra exempel:


    /* P�verkar endast IE 6 och tidigare */
    * html {color:#000;}
    
    /* P�verkar b�de IE 6 och IE 7 */
    * html {*color:#000;}
    
    /* P�verkar IE 7 och senare */
    html > body {color:#000;}
    

Genom att kombinera dessa hack i en fil som enbart laddas i Internet Explorer kan man tr�ffa r�tt med eventuella anpassningar f�r olika versioner.

## L�gg all kod i externa filer 
Undvik att ange CSS med hj�lp av `style`-attribut. Det f�rsv�rar underh�ll, saknar st�d f�r media-specifik CSS och g�r att webbl�sare inte kan cacha CSS-koden. All CSS b�r i f�rsta hand specificeras i externa filer och endast i undantagsfall i `style`-element i `head`-elementet eller i sista hand i `style`-attribut.

##Inl�nkning av CSS-filer
N�r man l�nkar in CSS-filer b�r man g�ra det p� ett s�tt som g�r att �ldre webbl�sare (som har obefintligt eller d�ligt st�d f�r CSS) inte applicerar de regler de inneh�ller. Man b�r ocks� ange vilket eller vilka medier respektive CSS-fil �r avsedd f�r.

Om behovet finns, vilket det ofta g�r, kan man ocks� ladda en fil som inneh�ller fixar f�r �ldre versioner Internet Explorer f�r Windows, som har betydligt buggigare och s�mre st�d f�r CSS �n �vriga webbl�sare. Detta g�ller s�rskilt IE 7 och �ldre. I IE 8 �r st�det f�r CSS 2.1 j�mf�rbart med modernare webbl�sare, men �ven den versionen saknar st�d f�r CSS 3.

H�r �r ett exempel p� hur CSS-filer kan laddas in f�r att g�mma dem fr�n en del �ldre webbl�sare samt hur man skickar en IE-specifik CSS-fil till enbart Internet Explorer 8 och �ldre:


    <style media="screen">
        @import '/css/main.css';
    </style>
    <!-- [ 9 ]  ( 9 ) (IE)(lt)(if)>
    <link rel#"stylesheet" href"/css/ie.css" type#"text/css" media"screen" />
    <! [ endif ]  ( endif ) -->
    <link rel#"stylesheet" href"/css/print.css" type#"text/css" media"print" />
    

Med "�ldre webbl�sare" avses h�r i f�rsta hand Netscape 4 och �ldre, Internet Explorer f�r Mac samt Internet Explorer 4 och �ldre f�r Windows. De laddar i detta fall inte in CSS-filen som anges med `@import`.

`media`-attributet anv�nds f�r att styra vilket eller vilka media de olika CSS-filerna anv�nds till. Genom att ange `media#"screen"` p� `style`-elementet kommer filerna som laddas med `@import` att endast anv�ndas f�r visning p� sk�rm, och inte vid utskrift. Omv�nt kommer filen som laddas med `link`-elementet att enbart anv�ndas vid utskrift eftersom `link`-elementet inneh�ller `media"print"`. Det g�r att man enkelt kan g�ra s� att till exempel layout, typsnitt och textstorlek automatisk anpassas f�r utskrift n�r anv�ndaren skriver ut ett dokument fr�n sin webbl�sare, utan att utvecklaren beh�ver skapa en s�rskild sida f�r utskrift.

Avsnittet som laddar in en CSS-fil enbart f�r Internet Explorer f�r Windows anv�nder en teknik som Microsoft kallar f�r [Conditional Comments](http://msdn2.microsoft.com/en-us/library/ms537512(VS.85).aspx ). Den st�ds av Internet Explorer 5-9 (kommer inte att st�djas av IE10). �vriga webbl�sare behandlar denna typ av kommentar som en vanlig HTML-kommentar, bortser fr�n inneh�llet och laddar f�ljaktligen inte in CSS-filen som anges d�r.

##Validering
Ta f�r vana att validera all CSS regelbundet, och s�rskilt f�re leverans. �ven om fel i CSS i m�nga fall inte �r lika kritiska som felaktigheter i HTML kan man ofta hitta svaret till konstigheter eller webbl�sarskillnader i presentationen i felaktig CSS. Det kan vara s� enkelt som ett gl�mt semikolon i en regel.

###W3C:s tj�nst f�r validering av stilmallskod
CSS valideras med hj�lp av W3C:s tj�nst f�r validering av stilmallskod (h�danefter kallad CSS-valideraren), en gratistj�nst som finns p� http://jigsaw.w3.org/css-validator/.

I CSS-validerarens webbaserade gr�nssnitt kan man ange den kod som ska valideras genom att:

  * ange en URL
  * ladda upp en fil
  * klistra in kod i ett textf�lt

Avancerade inst�llningar kan g�ras vid behov. Observera att CSS-valideraren i nul�get �r f�rinst�lld p� att validera mot CSS 2.1-specifikationen. Om stilmallarna anv�nder selektorer eller egenskaper som definieras i en senare version av CSS m�ste man manuellt ange vilken version valideraren ska anv�nda. Val f�r detta finns i validerarens ut�kade gr�nssnitt.

Var medveten om att CSS-egenskaper som anv�nder s� kallade [vendor-prefix](http://www.w3.org/TR/CSS21/syndata.html#vendor-keywords ) (till exempel `-moz-`, `-webkit-` och `-o-`) normalt ger valideringsfel, vilket kan g�ra att man f�r m�ngder med fel som visserligen syntaxm�ssigt �r fel men �nd� �r avsiktliga. Det kan g�ra det sv�rt att se fel som man verkligen vill hitta. Genom att i CSS-validerarens ut�kade gr�nssnitt �ndra inst�llningen f�r "Vendor Extensions" till "Warnings" ger de i st�llet varningar, vilket minskar risken att man missar "riktiga" syntaxfel.

###Till�gg till webbl�sare
F�r att underl�tta valideringsarbetet kan man anv�nda diverse till�gg till webbl�sare f�r att slippa mata in stilmallens kod eller URL manuellt.

####Web Developer Extension (Firefox)
F�r [Firefox](http://www.mozilla.com/firefox/ ) finns till�gget [Web Developer Extension](http://chrispederick.com/work/webdeveloper/ ) som har funktioner f�r att automatiskt ladda upp kod till CSS-valideraren. F�r att validera ett dokument laddar man det i webbl�saren och v�ljer "Tools/Validate CSS". Detta f�ruts�tter att dokumentet finns publikt �tkomligt, det vill s�ga att det inte �r skyddat av till exempel inloggning.

F�r att validera dokument som inte �r publikt �tkomliga kan man i st�llet v�lja "Tools/Validate Local CSS", varvid koden, inte sidans URL, skickas till CSS-valideraren.

Notera att detta validerar mot CSS 2.1 om man inte �ndrar inst�llningarna i Web Developer Extension.

####Internet Explorer Developer Toolbar
I Internet Explorer 8 och senare finns ett inbyggt utvecklingsverktyg som precis som Web Developer Extension automatiskt laddar upp den aktuella sidans kod till CSS-valideraren.

###Tolkning av resultaten
Om det finns fel i koden som valideras listas de p� resultatsidan som skapas av CSS-valideraren. F�r varje fel visas vilken rad det finns p� samt m�jliga orsaker till felet.

Helst vill man slippa valideringsfel i sin CSS-kod. Det kan dock vara sv�rt att n� dit n�r man anv�nder CSS 3 eftersom CSS-valideraren inte har st�d f�r alla CSS 3-moduler. Valideringsfel orsakade av egenskaper som beskrivs i de olika CSS 3-modulerna f�r man d�rf�r acceptera. I dessa fall �r det upp till utvecklaren att manuellt kontrollera att man har anv�nt korrekt syntax.

Andra undantag g�ller n�r valideringsfelen �r isolerade till en webbl�sarspecifik CSS-fil f�r Internet Explorer. I vissa fall beh�ver man anv�nda felaktig, webbl�sarspecifik CSS f�r att komma tillr�tta med ofullkomligheter i Internet Explorer, fr�mst i version 7 och �ldre. Se avsnittet "Inl�nkning av CSS-filer" f�r mer information om hur man g�r f�r att en CSS-fil enbart ska l�sas in av Internet Explorer.

En CSS-validering genererar ofta ett flertal varningar om att endast f�rgrunds- eller bakgrundsf�rg �r specificerat i en deklaration. Detta �r endast varningar som �r till f�r att g�ra utvecklaren uppm�rksam p� att det kan orsaka problem i kombination med anv�ndarens inst�llningar. I praktiken inneb�r det dock s�llan n�got problem.

Mer utf�rlig information om denna typ av varning finns i artikeln [CSS Validator colour warnings are not errors](http://www.456bereastreet.com/archive/200610/css_validator_colour_warnings_are_not_errors/ ).

###�tg�rdande av fel
Valideringsfel som �r faktiska och oavsiktliga fel ska korrigeras. Fel som inte kan �tg�rdas och inte beror p� anv�ndning av CSS 3-moduler som CSS-valideraren saknar st�d f�r ska dokumenteras.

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
