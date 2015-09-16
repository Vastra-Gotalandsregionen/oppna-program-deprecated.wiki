



#Riktlinjer f�r gr�nssnittsprogrammering

##Inneh�ll


*Riktlinjer f�r gr�nssnittsprogrammering
 *Inneh�ll
 *Sammanfattning
 *Introduktion
 *Inga insticksprogram ska anv�ndas
 *HTML
  *Validering
   *W3C:s tj�nst f�r validering av uppm�rkningskod
   *HTML Validator Extension f�r Firefox
  *Ramverk
   *Doctype
*"1.0" encoding
   *Spr�k
*"http://www.w3.org/1999/xhtml" xml:lang
   *Teckenkodning
*"Content-type" content
   *Metadata
*"keywords" content
*"description" content
*"schema.DC" href
*"schema.DCTERMS" href
*"DC.title" content
*"DC.identifier" scheme
*"DC.creator" content
*"DC.publisher" content
*"DC.description" content
*"DCTERMS.modified" scheme
*"DCTERMS.created" scheme
*"DC.type" scheme
*"DC.format" scheme
   *Inl�nkning av CSS-filer
*"text/css" media
*"stylesheet" href
*"text/css" media
*"stylesheet" href
*"text/css" media
*"screen,projection"`  p� `style`-elementet kommer filerna som laddas med `@import` att endast anv�ndas f�r visning p� sk�rm eller projektor, och inte vid utskrift. Omv�nt kommer filen som laddas med `link`-elementet att enbart anv�ndas vid utskrift eftersom `link`-elementet inneh�ller `media
   *Inl�nkning av !JavaScript-filer
*"text/javascript" src
*"text/javascript" src
*"text/javascript" src
*"text/javascript" src
   *`body`-elementet
   *Portlets/moduler
*"module-mymodule" class
  *Allm�nna riktlinjer
   *�verspecificera inte
*"#" class
*"#" class
*"#" class
   *Undvik inline-CSS
   *Undvik event handlers i HTML-kod
 *CSS
  *Validering
  *Ramverk
*"doc3" class
*"hd"` och `id
* head, bd 
*"doc3"` till `id
  *Allm�nna riktlinjer
   *Skrivregler
   *Anv�nd shorthand
   *Ange egenskaper i en konsekvent ordning
   *Undvik CSS-hack
   *Anv�nd enhetlig namngivning f�r klasser och id
 *!JavaScript
  *Validering
  *Ramverk
  *Kommentarer
  *Skrivregler
  *Allm�nna riktlinjer
   *G�r ingen interaktion beroende av mus
   *G�r inga antaganden
 *Referenser

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r hur gr�nssnittskod f�r webbl�sningar ska skrivas. De gr�nssnittsspr�k som omfattas av dokumentet �r HTML/XHTML, CSS och !JavaScript._

_I dokumentet h�nvisas ofta till den HTML-baserade gr�nssnittsprototyp som dokumenteras p� och finns att ladda ner fr�n https://github.com/Vastra-Gotalandsregionen//oppna-program-portalramverk/.

_Dokumentets m�lgrupp �r i f�rsta hand gr�nssnitts- och systemutvecklare som ska leverera webbl�sningar. Goda kunskaper om gr�nssnittsprogrammering med HTML, CSS och !JavaScript f�ruts�tts._

##Introduktion
Detta dokument behandlar riktlinjer f�r HTML, CSS och !JavaScript. Webbl�sningar inom VGR ska f�rlita sig p� � och anpassa sig efter � webbl�sarnas st�d f�r dessa �ppna webbstandarder.

##Inga insticksprogram ska anv�ndas
F�r att n� s� m�nga som m�jligt ska all funktionalitet baseras p� �ppna webbstandarder � HTML, CSS, !JavaScript, SVG, XML, med flera. *Insticksprogram som till exempel Silverlight eller Flash ska inte anv�ndas.*

##HTML
Att skriva bra HTML-kod handlar inte bara om att validera den, �ven om det naturligtvis �r en mycket viktig del. Det finns en m�ngd andra saker man beh�ver ta h�nsyn till f�r att slutresultatet ska bli tillg�ngligt, interoperabelt och enkelt att underh�lla. H�r beskrivs en del av de mest grundl�ggande sakerna man b�r t�nka p�.

F�r uppm�rkning av webbl�sningar inom VGR ska i f�rsta hand [XHTML 1.0 Strict](http://www.w3.org/TR/xhtml1/ ) anv�ndas. Det �r inget sj�lv�ndam�l att anv�nda XHTML � i praktiken fungerar HTML 4.01 lika bra. Dock �r XHTML-syntaxen tydligare och d�rmed enklare f�r utvecklare att l�sa, och allt fler verktyg �r f�rinst�llda p� att generera XHTML-syntax. Det blir helt enkelt enklare.

N�r det g�ller [HTML5](http://www.w3.org/TR/html5/ ) och relaterade tekniker kan dessa ocks� komma ifr�ga. D� g�ller det i nul�get i f�rsta hand f�r mobilinriktade l�sningar eftersom en l�sning baserad p� webbstandarder i allm�nhet �r att f�redra framf�r att bygga plattformsspecifika "appar".

Det kan ocks� vara relevant att anv�nda HTML5 f�r webbl�sningar som inte �r specifikt mobilinriktade. Om man v�ljer att anv�nda HTML5 m�ste man s�kerst�lla att det inte st�ller till med problem i de webbl�sare som �nnu inte st�der HTML5 s�rskilt v�l. Dit h�r i f�rsta hand Internet Explorer 8 och tidigare. Som vid all gr�nssnittutveckling g�ller det att ha [Progressive Enhancement](http://en.wikipedia.org/wiki/Progressive_enhancement ) som en ledstj�rna och hela tiden vara medveten om hur �ldre webbl�sare hanterar nya element och attribut.

###Validering
Ta f�r vana att validera all HTML regelbundet, och s�rskilt f�re leverans. Validering �r en utm�rkt hj�lp f�r att kontrollera att inga misstag har slunkit in i koden, och korrekt skriven HTML �r en grundf�ruts�ttning f�r interoperabilitet, tillg�nglighet och framtidss�kring.

Det finns flera olika kostnadsfria verktyg som hj�lper till med validering av HTML.

####W3C:s tj�nst f�r validering av uppm�rkningskod
HTML valideras s�krast med hj�lp av W3C:s tj�nst f�r validering av uppm�rkningskod (HTML-valideraren), en gratistj�nst som finns p� http://validator.w3.org/.

I HTML-validerarens webbaserade gr�nssnitt kan man ange vilken kod som ska valideras genom att:

  * ange en URL
  * ladda upp en fil
  * klistra in sidans kod i ett textf�lt

Avancerade inst�llningar kan g�ras vid behov.

M�nga textredigerare och webbl�sare har, antingen inbyggt eller som till�gg, funktionalitet f�r att automatiskt ladda upp HTML-kod till HTML-valideraren och rapportera eventuella problem.

W3C:s validerare �r dock den officiella HTML-valideraren som �r den som g�ller om tveksamheter uppst�r.

####HTML Validator Extension f�r Firefox
Ett mycket anv�ndbart till�gg f�r webbl�saren [Firefox](http://www.mozilla.com/firefox/ ) �r [HTML Validator Extension](http://users.skynet.be/mgueury/mozilla/ ). Till�gget kan st�llas in s� att det anv�nder samma algoritm som W3C:s HTML-validerare, vilket g�r det mycket p�litligt. Det kompletterar dessutom kodvalideringen med [Tidy](http://tidy.sourceforge.net/ ), ett verktyg som f�rutom kodsyntax kan varna f�r m�jliga tillg�nglighetsproblem.

Den rekommenderade inst�llningen f�r HTML Validator Extension �r "Serial", vilket inneb�r att koden f�rst kontrolleras med SGML-algoritmen (den som HTML-valideraren anv�nder) och sedan med Tidy. Denna kombination hj�lper till att hitta m�nga fel och potentiella orsaker till kompatibilitetsproblem.

HTML Validator Extension validerar automatiskt alla sidor man �ppnar i webbl�saren, och den g�r det lokalt utan att skicka n�gon kod till en annan server. Det g�r verktyget mycket l�mpligt f�r milj�er som �r inloggningsskyddade eller under utveckling, och att det alltid �r aktivt g�r att det �r mycket enkelt att kontrollera att man anv�nder korrekt HTML-syntax.

En nackdel med HTML Validator Extension �r att den �nnu inte hanterar HTML5 korrekt.

###Ramverk
Det finns inget strikt ramverk f�r strukturering av HTML-kod inom VGR, men inom ramen f�r Portalramverksprojektet har en prototypwebbplats tagits fram. Prototypen finns dokumenterad p� och kan laddas ner fr�n https://github.com/Vastra-Gotalandsregionen//oppna-program-portalramverk/, och kan med f�rdel anv�ndas som utg�ngspunkt och st�d vid HTML-kodning.

F�r att g�ra det enklare att f�rst� hur prototypen �r uppbyggd f�rklaras h�r delar av den �vergripande strukturen i HTML-koden.

####Doctype
Allra f�rst i varje HTML-dokument anges vilken Document Type Declaration (Doctype) som anv�nds. Som tidigare n�mnts �r det XHTML 1.0 Strict:


    <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
        "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
    

Notera att Doctype-koden inte ska f�reg�s av n�got annat �n whitespace � annars kommer Internet Explorer 6 att anv�nda [Quirks mode](http://en.wikipedia.org/wiki/Quirks_mode ).

Quirks mode inneb�r i korthet att webbl�sare renderar webbsidor p� ett bak�tkompatibelt s�tt i st�llet f�r att tolka HTML och CSS strikt enligt standarderna. Det g�r att det blir st�rre skillnader i hur webbl�sare beter sig, vilket i sin tur g�r det sv�rare att skriva HTML och CSS som ger samma resultat i alla webbl�sare.

I vissa b�cker och annan dokumentation f�reg�s Doctype av en XML-deklaration som kan se ut s� h�r:


    <?xml version#"1.0" encoding"UTF-8"?>
    

Detta leder till att IE 6 anv�nder Quirks mode, vilket allts� inte �r �nskv�rt. Eftersom XML-deklarationen inte �r obligatorisk f�rutom i vissa specialfall som inte �r applicerbara h�r b�r den helt enkelt utel�mnas.

####Spr�k
F�r att program, fr�mst talsynteser och s�kmotorer, ska kunna vara s�kra p� vilket talat spr�k dokumentets inneh�ll �r p� ska detta anges med hj�lp av attributen `xml:lang` och `lang` p� den �ppnande `html`-taggen. F�r ett dokument vars inneh�ll �r p� svenska ser det ut s� h�r:


    <html xmlns#"http://www.w3.org/1999/xhtml" xml:lang"sv" lang="sv">
    

Spr�ket anges med en kod enligt rekommendationerna i W3C:s dokument [Language tags in HTML and XML](http://www.w3.org/International/articles/language-tags/ ).

####Teckenkodning
Dokumentets teckenkodning ska alltid anges av webbservern via en http-header, men som ett komplement �r det bra att �ven ange det i dokumentet. Det g�rs med hj�lp av ett `meta`-element som ska vara det f�rsta elementet i `head`-elementet:


    <head>
        <meta http-equiv#"Content-type" content"text/html; charset=utf-8" />
    

Unicode (UTF-8) �r den rekommenderade teckenkodningen eftersom den �r den f�rvalda i XML och HTML och inneh�ller i princip alla tecken man kan t�nkas beh�va anv�nda f�r de allra flesta spr�k.

Mer utf�rlig information om teckenkodning finns i W3C:s dokument [Tutorial: Character sets & encodings in XHTML, HTML and CSS](http://www.w3.org/International/tutorials/tutorial-char-enc/ ).

####Metadata
Metadata underl�ttar f�r s�kmotorer och andra verktyg att hitta och anv�nda sig av information om ett dokument. Det kan till exempel g�ra s�kresultat i en intern s�kmotor mer tr�ffs�kra om s�kmotorn konfigureras f�r att anv�nda den metadata som finns i dokumenten.

Det finns flera olika s�tt att infoga metadata i HTML-dokument. I portalprototypen anv�nds Dublin Core f�r att ange en del grundl�ggande metadata med hj�lp av `meta`-element i `head`-elementet:


    <head profile="http://dublincore.org/documents/dcq-html/">
        <!-- Generell metadata -->
        <meta name#"keywords" content"relevanta nyckelord f�r denna sida" />
        <meta name#"description" content"En kort beskrivning av denna sidas inneh�ll." />
        <!-- Dublin Core -->
        <link rel#"schema.DC" href"http://purl.org/DC/elements/1.1/" />
        <link rel#"schema.DCTERMS" href"http://purl.org/dc/terms/" />
        <meta name#"DC.title" content"Dokumentets titel" />
        <meta name#"DC.identifier" scheme"DCTERMS.URI" content="http://vgregion.se/url-till-dokumentet/" />
        <meta name#"DC.creator" content"Dokumentets skapare" />
        <meta name#"DC.publisher" content"Organisationens namn" />
        <meta name#"DC.description" content"En kort beskrivning av dokumentets syfte och inneh�ll." />
        <meta name#"DCTERMS.modified" scheme"DCTERMS.W3CDTF" content="YYYY-MM-DD" />
        <meta name#"DCTERMS.created" scheme"DCTERMS.W3CDTF" content="YYYY-MM-DD" />
        <meta name#"DC.type" scheme"DCTERMS.DCMIType" content="Text" />
        <meta name#"DC.format" scheme"DCTERMS.IMT" content="text/html" />
    

Varje `meta`-elements v�rde anges i dess `content`-attribut och ska anpassas f�r varje dokument. Metadata g�ller allts� p� dokumentniv�, inte p� webbplatsniv�.

Mer information om infogning av metadata enligt Dublin Core:

  * [DCMI Metadata Terms](http://dublincore.org/documents/dcmi-terms/ )
  * [Expressing Dublin Core in HTML/XHTML meta and link elements](http://dublincore.org/documents/dcq-html/ )

Hur detaljerad metadata som �r rimligt att ange varierar mellan dokument och applikationer, men den m�ngd som finns i portalprototypen �r en grundm�ngd som b�r finnas med i alla VGR:s webbl�sningar om inte s�rskilda sk�l att utel�mna n�got av elementen finns.

####Inl�nkning av CSS-filer
N�r man l�nkar in CSS-filer b�r man g�ra det p� ett s�tt som g�r att �ldre webbl�sare (som har obefintligt eller d�ligt st�d f�r CSS) inte l�ser in dem. Vidare b�r man ocks� ange vilket eller vilka medier respektive CSS-fil �r avsedd f�r.

Om behovet finns kan man ocks� ladda en fil som inneh�ller fixar f�r Internet Explorer f�r Windows, som har betydligt buggigare och s�mre st�d f�r CSS �n �vriga aktuella webbl�sare. Detta g�ller s�rskilt IE 7 och �ldre. I IE 8 �r st�det f�r CSS 2.1 j�mf�rbart med modernare webbl�sare, men �ven den versionen saknar fortfarande st�d f�r CSS 3.

CSS-filerna i portalprototypen laddas in p� f�ljande s�tt f�r att g�mma dem fr�n �ldre webbl�sare samt ladda en fil med buggfixar f�r Internet Explorer 7 och �ldre:


    <style type#"text/css" media"screen,projection">
        @import '/css/grids-min.css'; /* YUI Grids CSS */
        @import '/css/main.css'; /* Global CSS */
        @import '/js/yui/assets/tabview.css'; /* CSS f�r YUI-widgets */
        @import '/js/yui/assets/border_tabs.css'; /* CSS f�r YUI-widgets */
        @import '/js/yui/assets/container.css'; /* CSS f�r YUI-widgets */
        @import '/js/yui/assets/skins/vgr/container.css'; /* CSS f�r YUI-widgets */
    </style>
    <!-- CSS f�r IE/Win -->
    <!-- [ 8 ]  ( 8 ) (IE)(lt)(if)>
    <link rel#"stylesheet" href"/css/ie.css" type#"text/css" media"screen" />
    <! [ endif ]  ( endif ) -->
    <!-- CSS f�r utskrift -->
    <link rel#"stylesheet" href"/css/print.css" type#"text/css" media"print" />
    

Med "�ldre webbl�sare" avses h�r i f�rsta hand Netscape 4 och �ldre, Internet Explorer f�r Mac samt Internet Explorer 4 och �ldre f�r Windows.

`media`-attributet anv�nds f�r att styra vilket eller vilka media de olika CSS-filerna anv�nds till. Genom att ange `media#"screen,projection"`  p� `style`-elementet kommer filerna som laddas med `@import` att endast anv�ndas f�r visning p� sk�rm eller projektor, och inte vid utskrift. Omv�nt kommer filen som laddas med `link`-elementet att enbart anv�ndas vid utskrift eftersom `link`-elementet inneh�ller `media"print"`. Det g�r att man enkelt kan g�ra s� att till exempel layout, typsnitt och textstorlek automatisk anpassas f�r utskrift n�r anv�ndaren skriver ut ett dokument fr�n sin webbl�sare, utan att utvecklaren beh�ver skapa en s�rskild sida f�r utskrift.

Avsnittet som laddar in en CSS-fil enbart f�r Internet Explorer f�r Windows anv�nder en teknik som Microsoft kallar f�r [Conditional Comments](http://msdn2.microsoft.com/en-us/library/ms537512(VS.85).aspx ). Den st�ds av Internet Explorer 5 och senare. �vriga webbl�sare behandlar denna typ av kommentar som en vanlig HTML-kommentar, bortser fr�n inneh�llet och laddar f�ljaktligen inte in CSS-filen som anges d�r.

Mer detaljerade riktlinjer kring CSS finns i avsnittet  [ #CSS CSS ]  ( #CSS CSS ) .

####Inl�nkning av !JavaScript-filer
Det sista inneh�llet i `head`-elementet i portalprototypen �r en rad `script`-element som laddar globala !JavaScriptfiler som anv�nds p� de flesta sidor i prototypen:


    <script type#"text/javascript" src"/js/yui/utilities.js"></script>
    <script type#"text/javascript" src"/js/yui/container-min.js"></script>
    <script type#"text/javascript" src"/js/yui/tabview-min.js"></script>
    <script type#"text/javascript" src"/js/vgr.global.js"></script>
    

Det �r dels filer fr�n !JavaScriptramverket [Yahoo! User Interface Library (YUI)](http://developer.yahoo.com/yui/ ) som laddas, dels en fil som inneh�ller globala script som �r specialskrivna f�r prototypen. Ordningen �r viktig eftersom filen `/js/vgr.global.js` inneh�ller funktioner som �r beroende av att �vriga filer laddats.

All !JavaScriptkod ska ligga i externa filer. I idealfallet skulle de ocks� ligga p� ett och samma st�lle i HTML-koden, men eftersom till exempel portlets i en portalmilj� inte alltid har m�jlighet att l�gga till saker i `head`-elementet g�r det ocks� att ladda in eventuella scriptfiler f�rst i varje enskild portlet. Exempel p� detta finns i portalprototypen.

Mer detaljerade riktlinjer kring !JavaScript finns i avsnittet  [ #JavaScript JavaScript ]  ( #JavaScript JavaScript ) .

####`body`-elementet
F�r mer avancerad gr�nssnittsfunktionalitet anv�nder portalprototypen kontroller fr�n YUI. F�r att de ska f� r�tt utseende har `body`-elementet ett klassnamn:


    <body class="yui-skin-vgr">
    

Mer information om hur man applicerar skins p� YUI-kontroller finns i [Understanding YUI Skins](http://developer.yahoo.com/yui/articles/skinning/ ).

####Portlets/moduler
I en portal kommer naturligtvis mycket av inneh�llet fr�n portlets. F�r att kunna ge alla ing�ende portlets ett gemensamt utseende och beteende beh�ver de vara uppbyggda enligt samma HTML-struktur. I portalprototypen ser kodskalet f�r en modul ut s� h�r:


    <div id#"module-mymodule" class"module">
        <h2>Modulrubrik</h2>
        <div class="module-content">
            <p>Modulinneh�ll</p>
        </div>
    </div>
    

Portletens inneh�ll ska allts� ligga i `<div class="module-content"></div>`.

En utf�rligare beskrivning av hur en modul �r uppbyggd finns i [Modul/portletstruktur](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/ModulStruktur ).

###Allm�nna riktlinjer
H�r f�ljer ett antal allm�nna riktlinjer f�r HTML som dels underl�ttar underh�ll, dels g�r det enklare att uppn� ett fullgott resultat.

####�verspecificera inte
Ett vanligt misstag �r att anv�nda on�digt m�nga klasser i sin HTML. N�r till exempel en lista ska m�rkas upp �r det n�stan aldrig n�dv�ndigt att ge varje listelement ett `class`-attribut. B�de CSS och !JavaScript kan komma �t de enskilda listelementen �nd� genom att utg� fr�n sj�lva listelementet.

Undvik att skriva s� h�r:


    <ul id="news-list">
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
    

Det �r n�stan alltid fullt tillr�ckligt, och d�rmed b�ttre, att skriva s� h�r:


    <ul id="news-list">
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
    

Motsvarande CSS skulle i det f�rsta fallet kunna se ut s� h�r:


    1. news-list .news-list-item .news-list-link { }
    

Men detta �r fullt tillr�ckligt och mycket enklare att l�sa:


    1. news-list a { }
    

####Undvik inline-CSS
Undvik att ange CSS med hj�lp av `style`-attribut. Det f�rsv�rar underh�ll, saknar st�d f�r media-specifik CSS och g�r att webbl�sare inte kan cacha CSS-koden. All CSS b�r i f�rsta hand specificeras i externa filer och i undantagsfall i `style`-element i `head`-elementet.

####Undvik event handlers i HTML-kod
Skriv inga event handlers f�r !JavaScript direkt i HTML-koden. Anv�nd alltid externt laddad !JavaScript. Anta att en funktion som heter `VGR.linkInfo.init()` ska k�ras n�r sidan har laddats. Skriv d� inte s� h�r:


    <body onload="VGR.linkInfo.init()">
    

L�gg i st�llet anropet i en extern fil och anv�nd funktionen [onDOMReady()](http://developer.yahoo.com/yui/docs/YAHOO.util.Event.html#method_onDOMReady ) som f�ljer med YUI:


    YAHOO.util.Event.onDOMReady(function() {
        VGR.linkInfo.init();
    });
    

Det g�r att k�ra flera funktioner p� detta s�tt. Det g�r �ven att ha flera f�rekomster av `onDOMReady()` i olika !JavaScriptfiler, vilket g�r att det blir mycket flexibelt att l�gga till eller ta bort !JavaScriptanrop. Fler exempel p� hur detta g�r till finns i portalprototypen, till exempel i de scriptfiler som laddas f�r enskilda "portlets".

##CSS
F�r att styra presentationen av webbl�sningar ska [CSS 2.1](http://www.w3.org/TR/CSS21/ ) plus de delar av CSS 3 som har implementerats av webbl�sare i tillr�ckligt h�g grad anv�ndas. Observera att det mycket v�l g�r att anv�nda CSS som inte st�ds av alla aktuella webbl�sare s� l�nge det inte medf�r att inneh�ll eller funktionalitet blir lidande i de webbl�sare som har ofullst�ndigt st�d.

###Validering
Ta f�r vana att validera all CSS regelbundet, och s�rskilt f�re leverans. �ven om fel i CSS i m�nga fall inte �r lika kritiska som felaktigheter i HTML kan man ofta hitta svaret till skillnader i presentationen i felaktig CSS. Det finns mer utf�rliga regler f�r hur webbl�sare ska hantera felaktig CSS �n det g�r f�r felaktig HTML, men det f�rekommer �nd� skillnader i hur de beter sig.

Det huvudsakliga verktyget f�r validering av CSS �r W3C:s CSS-validerare, en gratistj�nst som finns p� http://jigsaw.w3.org/css-validator/.

I CSS-validerarens webbaserade gr�nssnitt kan man ange den kod som ska valideras genom att:

  * ange en URL
  * ladda upp en fil
  * klistra in kod i ett textf�lt

Avancerade inst�llningar kan g�ras vid behov. Notera att CSS-valideraren �r f�rinst�lld p� att validera mot CSS 2.1-specifikationen. Om stilmallarna anv�nder selektorer eller egenskaper som definieras i en senare version av CSS m�ste man manuellt ange vilken version valideraren ska anv�nda. Val f�r detta finns i validerarens ut�kade gr�nssnitt.

Var medveten om att CSS-egenskaper som anv�nder s� kallade [vendor-prefix](http://www.w3.org/TR/CSS21/syndata.html#vendor-keywords ) alltid ger valideringsfel. Det inneb�r inte att de per automatik �r f�rbjudna att anv�nda, men man m�ste manuellt bortse fr�n dem n�r man anv�nder CSS-validering f�r att hitta riktiga fel som gl�mda semikolon eller annan felaktig syntax.

###Ramverk
I prototypen f�r portalramverket har ett s� kallat gridsystem anv�nts f�r att skapa layouten. Anledningen till detta �r att det underl�ttar f�r implementering av layoutval i Websphere Portal Server. Systemet som anv�nds �r [YUI Grids CSS](http://developer.yahoo.com/yui/grids/ ).

YUI Grids CSS g�r det m�jligt att genom att skapa en struktur av HTML-element med speciella klassnamn bygga upp i det n�rmaste obegr�nsat antal layouter utan att beh�va skriva ny CSS-kod f�r varje enskilt fall. Fullst�ndig dokumentation finns p� YUI Grids CSS-webbplatsen, men h�r �r ett exempel p� en tv�spaltslayout fr�n portalprototypen:


    <div id#"doc3" class"yui-t5">
        <div id="hd">
        </div>
        <div id="bd">
            <div id="yui-main">
                <div class="yui-b">
                </div>
            </div>
            <div class="yui-b">
            </div>
        </div>
    </div>
    

Det som g�r att detta blir en tv�spaltslayout (d�r den h�gra spalten har fast bredd) �r dels HTML-strukturen, dels klasserna.

  * `id="doc3"` g�r att hela layouten f�r 100% bredd och �r flexibel
  * `class="yui-t5"` skapar tv� spalter med en smal och fast spalt till h�ger
  * `id#"hd"` och `id"bd"` �r beh�llare f�r sidhuvud respektive inneh�ll (hd # head, bd  body)
  * `id="yui-main"` anger att detta element inneh�ller det som anses vara huvudinneh�ll
  * `class="yui-b"` anger att elementet �r ett inneh�llsblock som ska vara med i layouten

Genom att byta id och/eller klassnamn kan man enkelt skapa olika varianter av denna layout. Om man till exempel �ndrar `id#"doc3"` till `id"doc2"` blir layouten 950px bred och centrerad horisontellt.

###Allm�nna riktlinjer
H�r f�ljer ett antal allm�nna riktlinjer f�r CSS som dels underl�ttar underh�ll, dels g�r det enklare att uppn� ett fullgott resultat.

####Skrivregler
F�r att underl�tta samarbete mellan olika utvecklare s�v�l som framtida underh�ll �r det bra om man alltid anv�nder samma format n�r man skriver CSS-regler. I den CSS som �r skriven f�r portalprototypen har f�ljande format anv�nts (med enstaka undantag):

Regler med flera egenskaper:


    h1 {
        margin-bottom:1em;
        font-size:2em;
    }
    

Regler med en egenskap:


    h1 {font-size:2em;}
    

Regler med multipla selektorer:


    h1,
    h2,
    h3 {
        margin-bottom:0;
        font-family:Arial, Helvetica, sans-serif;
    }
    

####Anv�nd shorthand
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
    

Det finns som tidigare n�mnts ett flertal s�tt att skriva shorthand-CSS. F�r en fullst�ndig beskrivning av dessa, se W3C:s [CSS 2.1-specifikation](http://www.w3.org/TR/CSS21/ ).

####Ange egenskaper i en konsekvent ordning
F�r att underl�tta samarbete mellan olika utvecklare s�v�l som framtida underh�ll �r det bra om man alltid skriver enskilda egenskaper i CSS-regler i samma ordning. Ordningen har ingen praktisk betydelse f�r slutresultatet i webbl�saren, men om man som utvecklare vet att ordningen alltid �r densamma g�r det snabbare att s�tta sig in i koden och g�ra �ndringar.

I portalprototypen har f�ljande ordning anv�nts som riktlinje:


    display
    position
    top
    right
    bottom
    left
    z-index
    float
    clear
    width
    height
    margin
    padding
    list-style
    border
    border-width
    border-style
    border-color
    color
    background
    background-color
    background-image
    background-repeat
    background-position
    font
    font-weight
    font-size
    line-height
    font-family
    text-decoration
    text-align
    white-space
    

####Undvik CSS-hack
I de fall d�r skillnader i implementering mellan webbl�sare g�r det n�dv�ndigt att f�rse olika webbl�sare med olika CSS f�r att uppn� samma resultat �r det �nskv�rt att undvika s� kallade [CSS-hack](http://css-discuss.incutio.com/?page=CssHack ).

CSS-hack inneb�r att man utnyttjar webbl�sarbuggar och skillnader i CSS-implementationer f�r att g�mma enskilda CSS-regler fr�n vissa webbl�sare eller att ge webbl�sare med bristande CSS-st�d anpassade regler. Eftersom CSS-hack i de flesta fall bygger p� inofficiella buggar anses de av m�nga vara os�kra att anv�nda. Best practice �r att undvika dem s� l�ngt det �r m�jligt.

I praktiken �r det endast Internet Explorer som beh�ver f� anpassad CSS, eftersom �vriga webbl�sare som �r aktuella har mycket gott st�d f�r CSS. F�r Internet Explorer f�r Windows finns Conditional Comments som ett s�krare alternativ till CSS-hack. Conditional Comments beskrivs n�rmare i avsnittet "Inl�nkning av CSS-filer".

I den IE-specifika CSS-filen kan dock ett CSS-hack anv�ndas f�r att skilja olika versioner av IE �t. Det s� kallade [Star html-hacket](http://css-discuss.incutio.com/?page=StarHtmlHack ) fungerar endast i versioner tidigare �n 7 �  i IE 7 �r den bugg det baseras p� �tg�rdad. Eftersom det �r h�gst osannolikt att den buggen �terkommer i nyare versioner av IE �r det ett s�kert s�tt att p�verka endast IE 6 och tidigare. Exempel p� detta finns i filen `css/ie.css` i portalprototypen.

####Anv�nd enhetlig namngivning f�r klasser och id
Ytterligare en stilfr�ga som underl�ttar samarbetet mellan olika utvecklare �r att anv�nda samma skrivregler f�r id och klassnamn. I portalprototypen anv�nds enbart gemener, och klasser eller id som best�r av flera ord separeras med bindestreck. Exempel:


    1. login-status { }
    .search-module { }
    

##!JavaScript
Grundtanken med att anv�nda !JavaScript ska alltid vara att underl�tta f�r anv�ndaren, inte att g�ra utvecklarens jobb l�ttare. Dessutom ska man alltid vara medveten om vad som h�nder n�r en anv�ndares webbl�sare inte har !JavaScript aktiverat.

All !JavaScript som anv�nds i VGR:s webbl�sningar ska vara applicerad enligt principen f�r [Progressive enhancement](http://en.wikipedia.org/wiki/Progressive_enhancement ). I korthet inneb�r det att man f�rst bygger en grundfunktionalitet som inte kr�ver !JavaScript, och d�refter f�rfinar interaktionen genom att till exempel validera formul�rinmatning i webbl�saren eller ladda nytt inneh�ll med hj�lp av Ajax. P� s� s�tt kommer anv�ndare vars webbl�sare saknar st�d f�r !JavaScript att f� en mer rudiment�r, men �nd� fungerande, interaktion i st�llet f�r att bli utest�ngda.

###Validering
!JavaScriptkod valideras inte p� samma s�tt som HTML eller CSS, men det finns verktyg som �r utm�rkta hj�lpmedel f�r att hitta felaktigheter och potentiella k�llor till buggar. [JSLint](http://www.jslint.com/ ) �r ett s�dant.

Som namnet avsl�jar �r JSLint en s� kallad lint checker, ett program som rapporterar kodsekvenser som kan misst�nkas skapa problem. Programmet �r skrivet helt i !JavaScript och k�rs i webbl�saren. Det uppmuntrar ocks� till gemensamma och tydliga skrivregler som minskar risken f�r missf�rst�nd och buggar.

Det g�r att g�ra en del inst�llningar som styr hur h�rd kontrollen som g�rs �r. Rekommenderade inst�llningar f�r !JavaScript som ska anv�ndas i webbl�sare �r f�ljande:

  * Strict whitespace
  * Assume a browser
  * Disallow undefined variables
  * Disallow leading `_` in identifiers
  * Disallow == and !=

All !JavaScriptkod som anv�nds i webbl�sningar inom VGR b�r kontrolleras med hj�lp av JSLint.

###Ramverk
Som en grund f�r !JavaScriptprogrammering inom portalprototypen har ramverket [YUI](http://developer.yahoo.com/yui/ ) anv�nts, men [jQuery](http://jquery.com/ ) kan ocks� anv�ndas. De flesta script bygger p� det och anv�nder sig av funktionalitet fr�n YUI f�r att f�renkla och snabba upp programmeringen. Den version av YUI som anv�nds i prototypen �r 2.4.1, men YUI har uppdaterats sedan prototypen byggdes.

N�r anv�ndningen av ett !JavaScriptbibliotek �r befogat b�r jQuery anv�ndas i f�rsta hand. F�r att undvika krockar och inladdning av on�dig kod b�r inte fler �n ett bibliotek anv�ndas samtidigt om inte mycket goda sk�l finns.

Mer utf�rlig information om !JavaScriptramverk finns i dokumentet [Bibliotek och ramverk f�r JavaScript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Bibliotek_och_ramverk_for_JavaScript ).

###Kommentarer
Anv�nd g�rna JSDoc-syntax f�r att kommentera !JavaScript. JSDoc �r ett verktyg som anv�nder kommentarer i !JavaScript f�r att generera en HTML-fil med dokumentation av scriptet. Mer information om JSDoc finns p� [JSDoc Toolkit](http://jsdoctoolkit.org/ ).
 
H�r �r ett exempel p� hur JSDoc-syntax ser ut, h�mtat fr�n portalprototypen:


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
    

Se de !JavaScriptfiler som anv�nds i portalprototypen f�r fler exempel p� JSDoc-syntax.

F�rutom att det underl�ttar skapandet av dokumentation uppmuntrar JSDoc �ven till kommentering av funktioner, vilket underl�ttar vid framtida underh�ll och �verl�mning till andra utvecklare.

###Skrivregler
Precis som f�r �vrig kod underl�ttar det samarbete och underh�ll om alla anv�nder samma skrivregler. De konventioner som anv�nts i portalprototypen �r till stor del baserade p� de som finns i dokumentet [Code Conventions for the JavaScript Programming Language](http://javascript.crockford.com/code.html ).

F�r egenutvecklade script anv�nds i portalprototypen ett "VGR"-prefix f�r att minimera risken f�r namnkrockar. I varje fil som definierar script som ska anv�nda sig av detta prfix finns f�rst denna rad:


    if (typeof VGR === "undefined") { var VGR = {}; }
    

D�r kontrolleras om variabeln `VGR` finns, och om inte s� skapas den. D�refter l�ggs nya funktioner in under den p� f�ljande s�tt:


    VGR.clearCookies = function() {
        ...
    }
    

P� s� s�tt skyddas alla funktioner och variabler fr�n andra script.

###Allm�nna riktlinjer
H�r f�ljer ett antal allm�nna riktlinjer som dels underl�ttar underh�ll, dels g�r det enklare att uppn� ett fullgott resultat.

####G�r ingen interaktion beroende av mus
Ett mycket vanligt misstag vid implementering av !JavaScriptl�sningar �r att skapa interaktivitet som kr�ver mus. Anv�ndare som endast anv�nder tangentbordet f�r att navigera flyttar oftast inte muspekaren, utan flyttar i st�llet tangentbordsfokus genom att tabba sig fram eller med hj�lp av andra kortkommandon. Det inneb�r att de endast kan interagera med element som kan f� tangentbordsfokus, det vill s�ga l�nkar och formul�rkontroller.

Att g�ra funktionalitet beroende av mus, till exempel drag-and-drop utan tangentbordsalternativ, inneb�r d�rf�r stora tillg�nglighetsproblem och f�r ej f�rekomma.

####G�r inga antaganden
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

##Referenser
  1.  XHTML 1.0 Strict: http://www.w3.org/TR/xhtml1/
  1.  W3C Markup Validation Service: http://validator.w3.org/
  1.  Firefox: http://www.mozilla.com/firefox/
  1.  HTML Validator Extension: http://users.skynet.be/mgueury/mozilla/
  1.  Tidy: http://tidy.sourceforge.net/
  1.  Quirks mode: http://en.wikipedia.org/wiki/Quirks_mode
  1.  Language tags in HTML and XML: http://www.w3.org/International/articles/language-tags/
  1.  Tutorial: Character sets & encodings in XHTML, HTML and CSS: http://www.w3.org/International/tutorials/tutorial-char-enc/
  1.  DCMI Metadata Terms: http://dublincore.org/documents/dcmi-terms/
  1.  Expressing Dublin Core in HTML/XHTML meta and link elements: http://dublincore.org/documents/dcq-html/
  1.  About Conditional Comments: http://msdn2.microsoft.com/en-us/library/ms537512(VS.85).aspx
  1.  YUI: http://developer.yahoo.com/yui/
  1.  jQuery: http://jquery.com/
  1.  Understanding YUI Skins: http://developer.yahoo.com/yui/articles/skinning/
  1.  onDOMReady: http://developer.yahoo.com/yui/docs/YAHOO.util.Event.html#method_onDOMReady
  1.  CSS 2.1 Specification: http://www.w3.org/TR/CSS21/
  1.  The W3C CSS Validation Service: http://jigsaw.w3.org/css-validator/
  1.  Yahoo! UI Library: Grids CSS: http://developer.yahoo.com/yui/grids/
  1.  CSS Hack: http://css-discuss.incutio.com/?page=CssHack
  1.  Star Html Hack: http://css-discuss.incutio.com/?page=StarHtmlHack
  1.  Progressive enhancement: http://en.wikipedia.org/wiki/Progressive_enhancement
  1.  JSLint: http://www.jslint.com/
  1.  JSDoc Homepage: http://jsdoc.sourceforge.net/
  1.  JSDoc Toolkit: http://jsdoctoolkit.org/
  1.  Code Conventions for the !JavaScript Programming Language: http://javascript.crockford.com/code.html
